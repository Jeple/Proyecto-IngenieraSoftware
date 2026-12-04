# Integración con el agente de voz «Jarvis» (API de herramientas de la farmacia)

**Versión:** v0.1 · **Fecha:** 4 de diciembre de 2026 · **Flujo n8n:** `US-23-api-agente.json` (id `farmaciaUS23agen`, activo)
**Evidencia de las pruebas reales:** [`docs/evidencia/integracion/agente-api-2026-12-03.md`](../evidencia/integracion/agente-api-2026-12-03.md) · [`docs/evidencia/integracion/catalogo-snapshot-2026-12-04.md`](../evidencia/integracion/catalogo-snapshot-2026-12-04.md)

Esta API permite que un agente de voz externo (Jarvis, en otra VM) consulte stock y precio,
cree una reserva y consulte el estado de un pedido **por HTTP**, sin pasar por Telegram.
Por dentro reutiliza los flujos ya probados del bot (US-04 consulta, US-05 reserva, US-06
estado): la API solo adapta la entrada, invoca el subflujo y devuelve en JSON el texto que
el flujo habría enviado al vecino.

Además, la acción **`catalogo`** entrega en **una sola llamada** la foto completa del
catálogo con el stock disponible (los 16 medicamentos sintéticos y su precio), leyendo las
mismas hojas de Google Sheets que la consulta y **sin enviar mensajes por Telegram**. Sirve
para que el agente arme su contexto una vez y luego resuelva las consultas sin preguntar
producto por producto.

---

## 1. URL base y autenticación

| Entorno | URL base | Alcanzable desde |
|---|---|---|
| Local (mismo host que corre Docker) | `http://localhost:5678` | Solo el propio host: el puerto está publicado en `127.0.0.1:5678` |
| Misma VM (despliegue de la demo) | `http://127.0.0.1:5678` | El agente de voz corre en la misma VM que n8n: usa la API local, sin túnel |
| Público (otros agentes o Telegram) | `https://<tu-tunel-vigente>.trycloudflare.com` | Internet, vía el túnel de Cloudflare (la URL cambia si se reinicia el túnel) |

> **URL del túnel:** el túnel «rápido» de Cloudflare cambia de URL cada vez que se reinicia
> su contenedor. Para obtener la vigente:
> `docker logs farmacia-tunel-rapido 2>&1 | grep -o 'https://[a-z0-9-]*\.trycloudflare\.com' | tail -1`
> En el despliegue de demostración hay además una **autocuración**: un *timer* de systemd
> (`farmacia-webhook-repair.timer`) revisa cada 3 minutos que el webhook de Telegram apunte a
> la URL vigente y lo re-registra si cambió (script `reparar-webhook.sh`).

**Todas** las llamadas son `POST {URL_BASE}/webhook/agente` con:

```http
Content-Type: application/json
x-agente-secret: <TELEGRAM_WEBHOOK_SECRET>
```

- El valor de `x-agente-secret` es el mismo `TELEGRAM_WEBHOOK_SECRET` que usa el bot de
  Telegram; se entrega por canal seguro (no se versiona ni se escribe en la URL).
- Si falta el encabezado o el valor no coincide, la API responde **HTTP 401** con
  `{"ok":false,"error":"no autorizado"}` (también para `salud`: no hay endpoint sin auth).
- No hay CORS: es una integración servidor-a-servidor.

---

## 2. Contrato

### Request

```json
{ "accion": "consulta" | "reserva" | "estado" | "salud" | "catalogo", "texto": "...", "chat_id": "<opcional>" }
```

| Campo | Obligatorio | Uso |
|---|---|---|
| `accion` | Sí | `consulta` (stock/precio), `reserva`, `estado`, `salud` (monitoreo), `catalogo` (foto completa del catálogo con stock). |
| `texto` | Sí salvo en `salud` y `catalogo` | Texto en lenguaje natural del vecino. Ver formato por acción. |
| `chat_id` | No | Chat de Telegram al que el subflujo envía su confirmación (y de donde se extrae el `reply`). Si se omite se usa `TELEGRAM_ADMIN_CHAT_ID`. Desde Jarvis conviene omitirlo. La acción `catalogo` no lo usa. |

### Response

- **HTTP 200** para toda acción válida y también para los errores de negocio o de
  infraestructura (así el agente siempre puede leer un JSON).
- **HTTP 401** solo por autenticación.

| Acción | Respuesta OK |
|---|---|
| `salud` | `{"ok":true,"servicio":"agente-farmacia","version":"v0.1"}` |
| `consulta` | `{"ok":true,"accion":"consulta","reply":"<texto de stock y precio>"}` |
| `estado` | `{"ok":true,"accion":"estado","reply":"<texto del estado del pedido>"}` |
| `reserva` | `{"ok":true,"accion":"reserva","reply":"<texto de confirmación>","codigo":"#FAR-XXXX"}` (`codigo` es `null` si el flujo rechazó la reserva) |
| `catalogo` | `{"ok":true,"accion":"catalogo","productos":[...],"generado":"<ISO>"}` (ver §3.5) |
| Error | `{"ok":false,"error":"<motivo>"}` |

Cada elemento de `productos` de la acción `catalogo` tiene estos campos:

| Campo | Tipo | Uso |
|---|---|---|
| `id` | text | Clave del catálogo, formato `MED-0001`. |
| `nombre` | text | Nombre comercial (`nombre_comercial` de la hoja `catalogo`). |
| `principio` | text | Principio activo (`principio_activo`). |
| `dosis` | text | Dosis del producto, p. ej. `75 mg`. |
| `precio` | integer | Precio unitario en pesos chilenos (`precio_unitario_clp`). |
| `stock` | integer | Disponible real = `stock_real - stock_reservado` de la hoja `inventario`. |
| `reservado` | integer | Unidades comprometidas por reservas vigentes (`stock_reservado`). |

La lista incluye solo productos activos (`activo = SI`), un producto sin fila de
inventario queda con `stock: 0` y `reservado: 0`, y el campo `generado` es la marca ISO
8601 del momento en que n8n armó la respuesta.

### Formatos de `texto`

- `consulta`: nombre del remedio o pregunta libre, p. ej. `pregabalina 75`, `hola, ¿hay pregavalina 75?`
  (la API quita saludos y muletillas antes del buscador difuso, igual que el router de Telegram).
- `estado`: un RUT (`11.111.111-1`) o un código (`#FAR-0001`). Sin uno de los dos la API
  responde `ok:false` con un mensaje explicativo (no se puede adivinar el pedido).
- `catalogo`: no lleva `texto` ni `chat_id`; solo `{"accion":"catalogo"}`.
- `reserva`: una sola frase con este formato exacto (el subflujo la interpreta igual que el
  mensaje de Telegram):

  ```text
  reservar <remedio> x<cantidad> rut <RUT>, <dirección>, <sector>
  ```

  `sector` debe ser uno de: **Peñalolén Alto**, **Peñalolén Nuevo**, **San Luis**.
  Ejemplo: `reservar neurogab 75 x1 rut 11.111.111-1, Pasaje Ficticio 123, Peñalolén Alto`.
  Si falta RUT, dirección, sector o la comuna no está cubierta, el `reply` explica qué
  falta y `codigo` queda en `null` (la reserva no se escribe).

---

## 3. Ejemplos `curl` (salidas verificadas el 3 y 4 de diciembre de 2026)

En los ejemplos se usa la variable de entorno `$AGENTE_SECRETO` para no escribir el secreto
en el historial; el valor es el `TELEGRAM_WEBHOOK_SECRET` del prototipo.

### 3.1 Salud (sin secreto → 401; con secreto → ok)

```bash
curl -s -X POST http://localhost:5678/webhook/agente \
  -H 'content-type: application/json' -d '{"accion":"salud"}'
# HTTP 401
# {"ok":false,"error":"no autorizado"}

curl -s -X POST http://localhost:5678/webhook/agente \
  -H 'content-type: application/json' -H "x-agente-secret: $AGENTE_SECRETO" \
  -d '{"accion":"salud"}'
# HTTP 200
# {"ok":true,"servicio":"agente-farmacia","version":"v0.1"}
```

### 3.2 Consulta de stock

```bash
curl -s -X POST http://localhost:5678/webhook/agente \
  -H 'content-type: application/json' -H "x-agente-secret: $AGENTE_SECRETO" \
  -d '{"accion":"consulta","texto":"hola, ¿hay pregavalina 75?"}'
```

```json
{"ok":true,"accion":"consulta","reply":"Pregalex 75 mg — $8.990 c/u. Stock disponible: 0 unidades. Producto agotado temporalmente. Bioequivalentes disponibles con stock:\n- Neurogab 75 mg — $7.490 c/u."}
```

### 3.3 Estado de un pedido

```bash
curl -s -X POST http://localhost:5678/webhook/agente \
  -H 'content-type: application/json' -H "x-agente-secret: $AGENTE_SECRETO" \
  -d '{"accion":"estado","texto":"estado 11.111.111-1"}'
```

```json
{"ok":true,"accion":"estado","reply":"Tu pedido #FAR-0003 está en revisión. Consulta en la farmacia. Sector: Peñalolén Alto."}
```

### 3.4 Reserva

```bash
curl -s -X POST http://localhost:5678/webhook/agente \
  -H 'content-type: application/json' -H "x-agente-secret: $AGENTE_SECRETO" \
  -d '{"accion":"reserva","texto":"reservar neurogab 75 x1 rut 11.111.111-1, Pasaje Ficticio 123, Peñalolén Alto"}'
```

```json
{"ok":true,"accion":"reserva","reply":"Reserva confirmada. Tu código es #FAR-0004 — Neurogab 75 mg x1, $7.490 en total. Su pedido quedó reservado por 12 horas. Envíe la foto de su receta médica a este chat indicando este código.","codigo":"#FAR-0004"}
```

> `reserva` **escribe** en la planilla (alta de pedido, descuento de stock y bitácora).
> Llamarla una sola vez por reserva. Si la conexión se corta, consultar antes de reintentar:
> `estado` con el RUT o el código devuelto.

### 3.5 Catálogo completo con stock (una sola llamada)

```bash
curl -s -X POST http://localhost:5678/webhook/agente \
  -H 'content-type: application/json' -H "x-agente-secret: $AGENTE_SECRETO" \
  -d '{"accion":"catalogo"}'
```

Respuesta (16 productos; se muestran los dos primeros, el resto sigue el mismo formato):

```json
{"ok":true,"accion":"catalogo","productos":[{"id":"MED-0001","nombre":"Pregalex","principio":"Pregabalina","dosis":"75 mg","precio":8990,"stock":0,"reservado":0},{"id":"MED-0002","nombre":"Neurogab","principio":"Pregabalina","dosis":"75 mg","precio":7490,"stock":65,"reservado":0}],"generado":"2026-12-04T04:21:50.438Z"}
```

> La respuesta completa (16 productos verbatim) está en
> [`docs/evidencia/integracion/catalogo-snapshot-2026-12-04.md`](../evidencia/integracion/catalogo-snapshot-2026-12-04.md).
> `stock` es el disponible real (`stock_real - stock_reservado`); `reservado` es
> `stock_reservado`. La acción solo lee Google Sheets: **no escribe** en la planilla ni
> envía mensajes por Telegram, así que puede llamarse libremente (por ejemplo, al iniciar
> el agente) y se puede cachear unos segundos del lado del cliente.

### 3.6 Errores de entrada (HTTP 200, `ok:false`)

```bash
curl -s -X POST http://localhost:5678/webhook/agente \
  -H 'content-type: application/json' -H "x-agente-secret: $AGENTE_SECRETO" \
  -d '{"accion":"estado","texto":"estado de mi pedido"}'
# {"ok":false,"error":"para \"estado\" indique un RUT (por ejemplo 11.111.111-1) o un código (por ejemplo #FAR-0001)"}
```

---

## 4. Definiciones de herramientas (formato OpenAI function-calling)

JSON listo para pegar en el arreglo `tools` del agente:

```json
[
  {
    "type": "function",
    "function": {
      "name": "consultar_stock",
      "description": "Consulta stock y precio de un medicamento en la Farmacia Comunitaria de Peñalolén. Úsela cuando el vecino pregunte si hay un remedio, cuánto cuesta o pida disponibilidad. Devuelve el precio en pesos, las unidades disponibles y, si está agotado, bioequivalentes disponibles con stock.",
      "parameters": {
        "type": "object",
        "properties": {
          "texto": {
            "type": "string",
            "description": "Lo que busca el vecino en lenguaje natural, con el nombre del remedio y la dosis si la menciona. Ejemplos: 'pregabalina 75', 'hola, ¿hay neurogab 75?', 'losartán 50'."
          }
        },
        "required": ["texto"],
        "additionalProperties": false
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "crear_reserva",
      "description": "Crea una reserva de un medicamento a nombre de un vecino. Requiere remedio, cantidad, RUT, dirección y sector de Peñalolén. Confirma con un código #FAR-XXXX y reserva el stock por 12 horas. Llámela UNA sola vez por reserva, cuando ya tenga todos los datos: si faltan datos, pídalos antes de invocar la herramienta.",
      "parameters": {
        "type": "object",
        "properties": {
          "remedio": {
            "type": "string",
            "description": "Nombre del remedio con la dosis si aplica, por ejemplo 'neurogab 75' o 'somnia 10'."
          },
          "cantidad": {
            "type": "integer",
            "minimum": 1,
            "description": "Unidades a reservar."
          },
          "rut": {
            "type": "string",
            "description": "RUT del vecino con guion y dígito verificador, por ejemplo '11.111.111-1'."
          },
          "direccion": {
            "type": "string",
            "description": "Calle y número de entrega, por ejemplo 'Pasaje Ficticio 123'."
          },
          "sector": {
            "type": "string",
            "enum": ["Peñalolén Alto", "Peñalolén Nuevo", "San Luis"],
            "description": "Sector de entrega en Peñalolén. Si el vecino indica otro, la reserva no se puede completar."
          }
        },
        "required": ["remedio", "cantidad", "rut", "direccion", "sector"],
        "additionalProperties": false
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "estado_pedido",
      "description": "Consulta el estado de un pedido de la farmacia por su RUT o por el código #FAR-XXXX de la reserva. Úsela para seguimiento: cuándo llega, si está en preparación, en ruta o entregado.",
      "parameters": {
        "type": "object",
        "properties": {
          "texto": {
            "type": "string",
            "description": "RUT (por ejemplo '11.111.111-1') o código de pedido (por ejemplo '#FAR-0001'). Debe incluir al menos uno de los dos."
          }
        },
        "required": ["texto"],
        "additionalProperties": false
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "consultar_catalogo",
      "description": "Devuelve en UNA sola llamada la foto completa del catálogo de la farmacia: todos los medicamentos activos con su precio y el stock disponible real. Úsela para cargar contexto al iniciar la conversación o para preguntas generales ('¿qué tienen?', '¿qué hay para el dolor?'); para una consulta puntual de un remedio use consultar_stock.",
      "parameters": {
        "type": "object",
        "properties": {},
        "additionalProperties": false
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "salud",
      "description": "Verifica que la API de la farmacia esté disponible y respondiendo. Úsela para monitoreo o antes de una demo; no es una consulta de negocio.",
      "parameters": {
        "type": "object",
        "properties": {},
        "additionalProperties": false
      }
    }
  }
]
```

### Cómo convertir cada llamada en el request HTTP

```js
const URL_AGENTE = 'http://127.0.0.1:5678'; // misma VM; desde otra máquina, la URL del túnel vigente
const SECRETO = process.env.AGENTE_SECRETO; // TELEGRAM_WEBHOOK_SECRET

function bodyDeHerramienta(nombre, args) {
  if (nombre === 'consultar_stock') return { accion: 'consulta', texto: args.texto };
  if (nombre === 'consultar_catalogo') return { accion: 'catalogo' };
  if (nombre === 'estado_pedido') return { accion: 'estado', texto: args.texto };
  if (nombre === 'salud') return { accion: 'salud' };
  if (nombre === 'crear_reserva') {
    // El subflujo US-05 espera una sola frase con este formato:
    const { remedio, cantidad, rut, direccion, sector } = args;
    return {
      accion: 'reserva',
      texto: `reservar ${remedio} x${cantidad} rut ${rut}, ${direccion}, ${sector}`
    };
  }
  throw new Error('herramienta desconocida: ' + nombre);
}

async function llamarAgente(nombre, args) {
  const r = await fetch(URL_AGENTE + '/webhook/agente', {
    method: 'POST',
    headers: { 'content-type': 'application/json', 'x-agente-secret': SECRETO },
    body: JSON.stringify(bodyDeHerramienta(nombre, args)),
    signal: AbortSignal.timeout(30000) // las acciones escriben en Google Sheets: 20-30 s
  });
  if (r.status === 401) throw new Error('credencial del agente inválida');
  const json = await r.json();
  if (!json.ok) throw new Error(json.error || 'la farmacia devolvió ok:false');
  return json; // { ok, accion, reply, codigo?, productos? }
}
```

---

## 5. Flujo sugerido de llamada

1. El agente escucha al vecino y detecta la intención.
2. **Catálogo (opcional):** si necesita el panorama completo (inicio de turno, pregunta
   general o para filtrar en voz alta), llama `consultar_catalogo` **una vez** y usa
   `productos` como contexto. No envía Telegram ni escribe en la planilla; para una
   consulta puntual basta `consultar_stock`.
3. **Consulta:** llama `consultar_stock` con lo que dijo el vecino. Lee `reply` en voz alta
   (incluye precio, stock y, si está agotado, alternativas). No inventa datos: todo lo que
   dice viene de la planilla oficial.
4. **Reserva:** si el vecino quiere reservar, junta **en la conversación** los cinco datos
   (remedio + cantidad, RUT, dirección y sector; el sector debe ser uno de los tres de
   Peñalolén). Recién entonces llama `crear_reserva` **una sola vez**. Lee el `reply` y,
   si viene `codigo`, dicta el `#FAR-XXXX`.
5. **Seguimiento:** para cualquier consulta posterior llama `estado_pedido` con el RUT o el
   código. No hace falta recordar el RUT entre llamadas: la farmacia lo busca en la planilla.
6. **Errores:** si `ok:false`, lee o adapta el `error`. Los errores de datos (falta RUT,
   sector no cubierto) se corrigen en la conversación; los de infraestructura se reintentan
   una vez como máximo.
7. **Salud / demo:** antes de la demo, `salud` para verificar que la API responde.

### Límites operativos a tener en cuenta

- **Latencia:** entre ~0,1 s (`salud`) y ~2-12 s (`consulta`/`reserva`). `catalogo` ronda
  los 2-3 s (dos lecturas de Google Sheets, sin Telegram; objetivo < 4 s). Configurar
  timeout ≥ 30 s.
- **Serialización:** n8n procesa una ejecución a la vez (`N8N_CONCURRENCY_PRODUCTION_LIMIT=1`).
  Las llamadas deben ser secuenciales, no en paralelo.
- **`chat_id`:** es el chat de Telegram donde los subflujos dejan la confirmación; si se
  envía uno inventado o al que el bot no puede escribir, la acción falla (HTTP 200 con
  `ok:false`). Omitirlo: usa el chat administrativo de la farmacia.
- **La confirmación también llega por Telegram** al chat configurado: es el mismo texto que
  devuelve la API. El canal de voz y el bot comparten la misma planilla y las mismas reglas.
  La acción `catalogo` es la única que **no** envía nada por Telegram: solo lee la planilla.
- **Reintentos:** `reserva` no debe reintentarse a ciegas; US-05 tiene una ventana anti-duplicados
  de 2 minutos y, ante una duda, `estado` con el RUT o el código confirma si se creó.

---

## 7. Agente conversacional de Telegram (demo)

Además de la voz, el agente «Jarvis» conversa por texto con el dueño en
**`@SrJarBot`**, con las mismas herramientas de la Farmacia (`consultar_stock`,
`crear_reserva`, `estado_pedido`) y una herramienta adicional para **iniciar una
llamada** (`llamar_al_usuario`).

### Arquitectura event-driven

No hay un agente autónomo escaneando: el agente solo se despierta con **eventos
determinísticos** y, si no pasa nada, no consume tokens.

| Gatillo | Qué despierta |
|---|---|
| Mensaje de texto del dueño en Telegram | Un turno del `ChatAgent` (LLM + herramientas + memoria) |
| `/callme [tema]` | `CallManager` → llamada SIP real |
| Llamada entrante del dueño | SIP auto-answer → agente de voz (Deepgram) |

### Comportamiento

- Responde en español de Chile, tratando de usted, con tono humano y frases cortas.
- Usa las **mismas** herramientas y datos que la voz (Google Sheets vía la API US-23).
- **Proactividad acotada:** si detecta frustración o ≥2 fallos seguidos de herramientas,
  ofrece una llamada; si el dueño responde «llámame», la inicia de verdad.
- **Memoria corta** por chat (16 mensajes, en RAM; se pierde al reiniciar).
- Nunca da indicaciones médicas; ante una urgencia deriva al SAMU 131.
- `/callme`, el guard de dueño y los avisos del sistema quedan igual que antes.

### Dónde está en el código

| Archivo | Rol |
|---|---|
| `src/jarvis/chat/agent.py` | `ChatAgent.responder` (bucle de herramientas, memoria, oferta de llamada) |
| `src/jarvis/telegram/bot.py` | Texto no-comando → ChatAgent; comandos y guard intactos |
| `src/jarvis/__main__.py` | Cableado: ChatAgent tras CallManager, inyectado en el bot |
| `tests/unit/test_chat_agent.py` | 32 pruebas del agente y del bot |

### Limitaciones conocidas

- La memoria es solo en RAM (no sobrevive reinicios).
- `llamar_al_usuario` y `crear_reserva` ejecutan acciones **reales** (llamada y reserva).
- Cada mensaje no-comando hace de 1 a 4 llamadas al LLM (mismo modelo que la voz).

---

## 8. Arquitectura del agente de voz (Deepgram vs NVIDIA NIM)

En una llamada conviven tres piezas con responsabilidades separadas. El audio **nunca**
viaja a NVIDIA: Deepgram convierte la voz en texto y es ese texto el que se envía al modelo.

```mermaid
sequenceDiagram
  participant V as Vecino (teléfono)
  participant J as Jarvis (VM, SIP)
  participant DG as Deepgram Voice Agent
  participant NIM as NVIDIA NIM (LLM)
  participant N8N as n8n / Google Sheets
  V->>J: audio RTP
  J->>DG: audio 8 kHz (mulaw)
  DG->>DG: STT (nova-3, español) + detección de turno
  DG->>NIM: transcripción (OpenAI-compatible, BYO-LLM)
  NIM-->>DG: respuesta en streaming (o function call)
  DG->>J: FunctionCallRequest (stock/reserva/estado)
  J->>N8N: API de herramientas US-23
  N8N-->>J: resultado (JSON)
  J->>DG: FunctionCallResponse
  DG->>NIM: resultado de la herramienta
  NIM-->>DG: respuesta final
  DG->>V: TTS (Aura-2, español)
```

| Función | Responsable | Detalle en la v0.1 |
|---|---|---|
| Oír (STT) | **Deepgram** | `nova-3`, español |
| Turnos, interrupciones y barge-in | **Deepgram** | Detección de fin de turno y confirmación de turno |
| Pensar / redactar | **NVIDIA NIM** | BYO-LLM de Deepgram, modelo de voz `stepfun-ai/step-5-preview` |
| Hablar (TTS) | **Deepgram** | `aura-2-javier-es`; saludo y frase de espera pre-sintetizados |
| Ejecutar acciones | **Jarvis (VM)** | `FunctionCallRequest` → API US-23 → Google Sheets |
| Contexto del turno | **Jarvis (VM)** | Prompt con catálogo (foto del inventario) y memoria reciente del chat |

Notas de operación:
- El chat de Telegram usa `deepseek-v4.1-flash` (OpenCode Go) y la voz `qwen3.8-flash` (OpenCode
  Go, primera respuesta medida 1,8–2,3 s), con las mismas herramientas y contexto.
- **SIP**: se ACKean los 401/407 estales del INVITE previo a la autenticación (RFC 3261); sin eso
  el proxy retransmitía el 407 y cortaba la llamada a los ~32 s.
- La memoria persistente de conversación vive en `/var/lib/jarvis/contexto.json` (últimos 12
  mensajes por persona, permisos 600) y se inyecta en el prompt de la llamada.
- Los datos de negocio (stock, pedidos, bitácora) viven en Google Sheets; la conversación no se
  escribe allí, solo las acciones de negocio (reserva, aprobación, despacho, expiración).


---

## 9. Harness de contexto del agente (voz y chat)

Un único módulo (`src/jarvis/contexto.py`, en el proyecto del agente) arma lo que «sabe» la IA,
para que el chat de Telegram y la llamada respondan igual y **sin guion fijo**:

1. **Hechos de la farmacia**: identidad, dirección (Av. Grecia 8735), sectores de despacho,
   plazo de 12 h, envío de receta, pago en Tesorería, urgencias (SAMU 131). Si un dato no está
   confirmado (por ejemplo el horario), el agente lo dice con honestidad en vez de inventarlo.
2. **Foto del catálogo**: 16 productos con precio y stock disponible, refrescada cada 20 s y
   tras cada reserva.
3. **Memoria de conversación**: últimas interacciones por persona (máximo 12, vencimiento 7 días),
   inyectadas al abrir la llamada.

Reglas de conversación: responder en orden libre lo que la persona pregunte, usar siempre las
herramientas para stock/reserva/estado, no inventar datos, derivar cuando corresponda y no colgar
por cuenta propia. El chat reintenta una vez si el proveedor falla de forma transitoria.

Evidencia de la auditoría sin guion (15/15): [`docs/evidencia/integracion/auditoria-final-2026-12-04.md`](evidencia/integracion/auditoria-final-2026-12-04.md).


---

## 10. Proveedores de IA de la demo (voz y chat separados)

| Canal | Proveedor | Modelo | Configuración |
|---|---|---|---|
| Voz | OpenCode Go | `qwen3.8-flash` (NIM quedó caído; respaldo en `/etc/jarvis/jarvis.env.bak-nim`) | `LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL` |
| Chat | OpenCode Go | `deepseek-v4.1-flash` (DeepSeek V4.1 Flash 1017) | `CHAT_LLM_BASE_URL`, `CHAT_LLM_API_KEY`, `CHAT_LLM_MODEL` |
| Esfuerzo | — | `reasoning_effort=low` en chat | `CHAT_REASONING_EFFORT` |

OpenCode exige la cabecera `x-opencode-session` (el cliente la añade por conversación) y un
`User-Agent` propio; el contrato LLM soporta cabeceras extra y esfuerzo de razonamiento.
El chat de Draft/Telegram y la voz usan el **mismo contexto de hechos y herramientas**, pero
el prompt de voz va compacto (sin la foto del catálogo) para minimizar la latencia.
Fallback: `LLM_*` y `CHAT_LLM_*` son independientes; existe copia de la configuración anterior
en `/etc/jarvis/jarvis.env.bak-nim`. Detalle y hallazgos: `evidencia/integracion/auditoria-final-2026-12-04.md`.
