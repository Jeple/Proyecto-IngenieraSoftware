# Evidencia · API de herramientas para el agente externo (US-23)

**Fecha:** 3 de diciembre de 2026, 20:26–20:27 (America/Santiago) · **Autor:** agente de ingeniería (subagente `api-agente`)
**Flujo probado:** `workflows/US-23-api-agente.json` — id `farmaciaUS23agen`, importado y **publicado/activo** en n8n.
**Entorno:** n8n 2.44.2 en el contenedor `farmacia-n8n` (`http://127.0.0.1:5678`), planilla sintética real (16 medicamentos), API real de Telegram.

> **Ajuste de entorno previo a la prueba:** el contenedor estaba configurado con
> `TELEGRAM_API_BASE=http://host.docker.internal:8090` (la base simulada de una corrida de
> integración anterior, cuyo simulador ya no estaba escuchando), por lo que los subflujos no
> habrían podido responder. Se recreó el contenedor con `docker compose` para volver a la
> configuración de `.env` (`TELEGRAM_API_BASE=https://api.telegram.org`) antes de probar.
> No se modificó `.env` ni el webhook del bot.
**Túnel usado:** `https://discussing-devices-consecutive-offers.trycloudflare.com` (publica n8n; el webhook de Telegram sigue apuntando a esa misma URL).

## Cómo se probó

- Script Node temporal (`fetch`) contra la API, equivalente a los `curl` de abajo; se usó un
  script para probar en orden las 4 acciones obligatorias y además los casos de error y el
  túnel, midiendo latencia. El secreto se leyó de `.env` y **no se imprimió** (en los
  comandos de reproducción va como `$AGENTE_SECRETO`).
- La respuesta `reply` se obtuvo del resultado del nodo *Execute Workflow*: el último nodo
  de US-04/US-05/US-06 es el envío a Telegram y la respuesta de la API (`result.text`) es
  el texto enviado. Se verificó empíricamente con esta corrida (ver más abajo).
- Las acciones `consulta`, `estado` y `reserva` enviaron su confirmación por Telegram al
  chat administrativo de la farmacia, igual que cuando el mensaje llega por el bot.
- La reserva de prueba escribió **una** orden sintética (cantidad 1) en la planilla; no se
  borró ningún dato.

## Resultado de las 4 pruebas obligatorias

| # | Prueba | HTTP | Latencia | Resultado |
|---|---|---|---|---|
| 1a | `salud` **sin** `x-agente-secret` | **401** | 95 ms | `{"ok":false,"error":"no autorizado"}` ✔ |
| 1b | `salud` **con** `x-agente-secret` | **200** | 57 ms | `{"ok":true,"servicio":"agente-farmacia","version":"v0.1"}` ✔ |
| 2 | `consulta` con `"hola, ¿hay pregavalina 75?"` | **200** | 3.510 ms | `reply` con precio, stock y bioequivalente ✔ |
| 3 | `estado` con `"estado 11.111.111-1"` | **200** | 2.642 ms | `reply` coherente (pedido encontrado por RUT) ✔ |
| 4 | `reserva` con `"reservar neurogab 75 x1 rut 11.111.111-1, Pasaje Ficticio 123, Peñalolén Alto"` | **200** | 11.845 ms | `reply` con código **#FAR-0004** ✔ |

### Salidas textuales (verbatim)

**1a. `salud` sin secreto — HTTP 401**

```http
POST /webhook/agente
content-type: application/json

{"accion":"salud"}
```

```json
{"ok":false,"error":"no autorizado"}
```

**1b. `salud` con secreto — HTTP 200**

```http
POST /webhook/agente
content-type: application/json
x-agente-secret: ***

{"accion":"salud"}
```

```json
{"ok":true,"servicio":"agente-farmacia","version":"v0.1"}
```

**2. `consulta` — HTTP 200**

```http
POST /webhook/agente
content-type: application/json
x-agente-secret: ***

{"accion":"consulta","texto":"hola, ¿hay pregavalina 75?"}
```

```json
{"ok":true,"accion":"consulta","reply":"Pregalex 75 mg — $8.990 c/u. Stock disponible: 0 unidades. Producto agotado temporalmente. Bioequivalentes disponibles con stock:\n- Neurogab 75 mg — $7.490 c/u."}
```

**3. `estado` — HTTP 200**

```http
POST /webhook/agente
content-type: application/json
x-agente-secret: ***

{"accion":"estado","texto":"estado 11.111.111-1"}
```

```json
{"ok":true,"accion":"estado","reply":"Tu pedido #FAR-0003 está en revisión. Consulta en la farmacia. Sector: Peñalolén Alto."}
```

**4. `reserva` — HTTP 200**

```http
POST /webhook/agente
content-type: application/json
x-agente-secret: ***

{"accion":"reserva","texto":"reservar neurogab 75 x1 rut 11.111.111-1, Pasaje Ficticio 123, Peñalolén Alto"}
```

```json
{"ok":true,"accion":"reserva","reply":"Reserva confirmada. Su código es #FAR-0004 — Neurogab 75 mg x1, $7.490 en total. Su pedido quedó reservado por 12 horas. Envíe la foto de su receta médica a este chat indicando este código.","codigo":"#FAR-0004"}
```

## Pruebas adicionales (misma corrida)

| # | Prueba | HTTP | Latencia | Salida |
|---|---|---|---|---|
| 3b | `estado` del pedido recién creado (`"estado #FAR-0004"`) | 200 | 3.879 ms | `{"ok":true,"accion":"estado","reply":"Tu pedido #FAR-0004 está esperando la foto de su receta. Tienes 12 horas para enviarla. Sector: Peñalolén Alto."}` |
| 5a | Acción desconocida (`"borrar"`) | 200 | 80 ms | `{"ok":false,"error":"accion no válida: \"borrar\" (use consulta, reserva, estado o salud)"}` |
| 5b | `estado` sin RUT ni código | 200 | 72 ms | `{"ok":false,"error":"para \"estado\" indique un RUT (por ejemplo 11.111.111-1) o un código (por ejemplo #FAR-0001)"}` |
| 5c | `consulta` con `chat_id` inventado (`987654321`, no es un chat real) | 200 | 10.361 ms | `{"ok":false,"error":"Bad request - please check your parameters"}` — esperado: el subflujo no puede enviar la confirmación a un chat inexistente. **Omitir `chat_id`** en el agente (usa el chat administrativo). |
| 6 | `salud` **a través del túnel de Cloudflare** | 200 | 156 ms | `{"ok":true,"servicio":"agente-farmacia","version":"v0.1"}` — el endpoint es alcanzable desde Internet. |

## Reproducción con `curl`

Con `AGENTE_SECRETO` = valor de `TELEGRAM_WEBHOOK_SECRET` (no versionado):

```bash
BASE=http://localhost:5678           # o la URL vigente del túnel
AGENTE=http://localhost:5678         # http://<host>:5678 solo desde el mismo host

# 1) 401 sin secreto
curl -s -o /dev/null -w '%{http_code}\n' -X POST "$AGENTE/webhook/agente" \
  -H 'content-type: application/json' -d '{"accion":"salud"}'
# 401

# 1b) salud con secreto
curl -s -X POST "$AGENTE/webhook/agente" \
  -H 'content-type: application/json' -H "x-agente-secret: $AGENTE_SECRETO" \
  -d '{"accion":"salud"}'
# {"ok":true,"servicio":"agente-farmacia","version":"v0.1"}

# 2) consulta
curl -s -X POST "$AGENTE/webhook/agente" \
  -H 'content-type: application/json' -H "x-agente-secret: $AGENTE_SECRETO" \
  -d '{"accion":"consulta","texto":"hola, ¿hay pregavalina 75?"}'

# 3) estado
curl -s -X POST "$AGENTE/webhook/agente" \
  -H 'content-type: application/json' -H "x-agente-secret: $AGENTE_SECRETO" \
  -d '{"accion":"estado","texto":"estado 11.111.111-1"}'

# 4) reserva (ESCRIBE una orden sintética; llamar una sola vez)
curl -s -X POST "$AGENTE/webhook/agente" \
  -H 'content-type: application/json' -H "x-agente-secret: $AGENTE_SECRETO" \
  -d '{"accion":"reserva","texto":"reservar neurogab 75 x1 rut 11.111.111-1, Pasaje Ficticio 123, Peñalolén Alto"}'
```

## Estado del flujo en n8n

- Importado con `n8n import:workflow --input=/tmp/us23-api-agente.json` → «Successfully imported 1 workflow».
- Publicado con `n8n publish:workflow --id=farmaciaUS23agen` y contenedor reiniciado para registrar el webhook.
- Export de verificación (`n8n export:workflow --all`): **10 workflows, los 10 activos**, incluido
  `farmaciaUS23agen · API para agente externo` (ACTIVO). Antes de esta entrega eran 9.
- `GET /healthz/readiness` → 200; `POST /webhook/agente` → responde (401/200 según el secreto).
- Webhook de Telegram re-verificado después del reinicio: `getWebhookInfo` → `ok:true`,
  URL `https://discussing-devices-consecutive-offers.trycloudflare.com/webhook/telegram-bot`,
  sin `last_error`. No se re-registró ni modificó.

## Pruebas automáticas

`node scripts/correr-pruebas.mjs` → **426/426 pruebas pasan en 14 suites** (evidencia:
`docs/evidencia/pruebas-unitarias/2026-12-03-23-36-resumen.md`). Antes de esta entrega eran
422/422: se agregaron 4 verificaciones estáticas nuevas en `scripts/test-workflows-n8n.mjs`
(6g–6j) para el webhook del agente y se ajustó la prueba del mapa para incluir el flujo 11.
`node scripts/test-workflows-n8n.mjs` → 43/43. `node scripts/test-mapa.mjs` → 11/11.

`node scripts/local/prueba-integracion.mjs --n 20` (n8n real en un contenedor aparte, Telegram
simulado, credenciales falsas) → **14/14 casos**, con **10/10 flujos importados y publicados**
(incluido `farmaciaUS23agen`); latencia del router p95 72 ms secuencial y 775 ms con 10
concurrentes. Evidencia: `docs/evidencia/integracion/integracion-2026-12-03-23-34.json`.

> Nota de mantenimiento: al correr esa prueba se detectó que `scripts/local/lib/n8n.mjs`
> marcaba como error la publicación cuando la CLI imprimía el aviso benigno
> «Error tracking disabled…». Se corrigió la detección (y se filtró ese aviso de
> `limpiarSalida`); sin el arreglo, `levantar` reportaba «publicados: 0/10» aunque la
> publicación hubiera funcionado.

## Efectos secundarios (controlados)

- Alta de **una** orden sintética `#FAR-0004` en la hoja `Pedidos` (reserva de prueba,
  cantidad 1, RUT ficticio `11.111.111-1`), con su movimiento en `Log_Reservas` y su fila
  en `Despachos`: es exactamente lo que produce una reserva real por Telegram.
- Confirmaciones enviadas al chat administrativo de la farmacia por la API real de Telegram
  (no se tocó el webhook del bot).
- No se borraron datos ni se modificaron los 9 flujos existentes.
