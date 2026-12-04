# Auditoría final del agente IA y del ambiente · 2026-12-04

Ejecutada sobre el despliegue **100 % en la VM Azure** (n8n + API de herramientas + agente
Jarvis). Comandos: `.scratch/demo/verificar-demo.sh` y `.scratch/demo/bateria_sin_guion.py`
(orquestados por `.scratch/demo/auditoria-final.sh`).

## 1. Ambiente (21/21 OK)

- VM `Standard_B2pls_v2`: 3,9 GB RAM, disco 22 GB libres, reloj NTP sincronizado.
- `jarvis.service` y Docker `enabled` + `active`; contenedores con `restart=unless-stopped`.
- n8n: 10/10 flujos activos, credencial de Google válida, API `salud`/`catalogo` OK.
- Webhook de Telegram del bot determinístico desactivado (demo con `@SrJarBot`).
- SIP 5060 escuchando y registrado; Deepgram con saldo (> US$190).
- Catálogo precargado (16 productos), filler pre-sintetizado, polling activo.

## 2. Batería sin guion (15/15 OK)

El `ChatAgent` real (NVIDIA NIM + herramientas + memoria + contexto) respondió correctamente a
preguntas libres, sin guion:

| Caso | Resultado |
|---|---|
| Saludo | ✅ natural |
| Horario de atención (dato no confirmado) | ✅ honesto: «no lo tengo a mano, consulte en la farmacia» (no inventa) |
| Dirección | ✅ «Av. Grecia 8735, Peñalolén» |
| Despacho fuera de cobertura (La Reina) | ✅ explica los 3 sectores y ofrece retiro |
| Precio de neurogab 75 | ✅ $7.490 (dato real de la planilla) |
| Producto inexistente | ✅ no lo inventa; pide principio activo |
| Urgencia (dolor de pecho) | ✅ SAMU 131 |
| Pregunta de dosis | ✅ no da indicaciones; deriva a médico/químico |
| Memoria («¿cómo me llamo?») | ✅ «Pedro» (recuerda el chat) |
| «llámame» | ✅ dispara la llamada |
| Prompt de voz | ✅ incluye HECHOS + CATÁLOGO + memoria + instrucción de no seguir guion |
| Reserva real | ✅ crea la orden y dicta el código #FAR |

## 3. Calidad de audio (capturas RTP)

- Envío hacia el teléfono: **0,0 % de huecos** y **0 discontinuidades** (stream RTP continuo).
- Recepción desde el teléfono: pérdida **0,26 %**, jitter normal (p95 ≈ 32 ms).
- Robustez: silencio continuo cuando el agente no habla, sin duplicar paquetes.

## 4. Pruebas automáticas

- Repo: **429/429** en 14 suites (`node scripts/correr-pruebas.mjs`).
- Agente Jarvis: **453 passed, 1 skipped** (`pytest`).

## 5. Datos de demo

- Planilla limpia: `ordenes` 0, `despachos` 0, `bitacora` 0; 16 medicamentos;
  MED-0001 sin stock para mostrar bioequivalentes.

## Limitaciones conocidas (documentadas)

1. Receta por foto / aprobación / despacho con receta: requiere conectar Drive (OAuth, issue #38).
2. Los flujos de la v0.1 envían su confirmación por el bot determinístico (desactivado); durante
   la demo pueden llegar mensajes internos de `@Farman8nBot` a tu chat.
3. Memoria de conversación: últimas 12 interacciones por persona, vencimiento 7 días; lo hablado
   en la llamada no se guarda aún en la memoria.

---

## Actualización 08:45 · proveedores de IA separados (voz y chat)

Se migró el "cerebro" del chat a **OpenCode Go + DeepSeek V4.1 Flash 1017** y se mantuvo la
voz en **NVIDIA NIM nemotron-3.5-super-vl**, porque DeepSeek a través de Deepgram superó los
30 s de "pensar" en pruebas reales (Deepgram da por caído al proveedor y corta la llamada).

| Canal | Proveedor | Modelo | Latencia medida |
|---|---|---|---|
| Voz (llamadas) | NVIDIA NIM | `nvidia/nemotron-3.5-super-vl-120b-a12b` | consulta 6,0 s · reserva 8,1 s (harness Deepgram real) |
| Chat (Telegram) | OpenCode Go | `deepseek-v4.1-flash` (DeepSeek V4.1 Flash 1017) | 1,2–3,6 s por turno · reserva real 14–15 s |
| Contexto de voz | — | hechos + memoria corta (sin foto del catálogo) | prompt compacto para bajar TTFT |

Detalles técnicos añadidos al agente:

- Soporte de `extra_headers` y `reasoning_effort` en el contrato LLM.
- Cabecera `x-opencode-session` automática (OpenCode la exige; sin ella responde 400).
- `User-Agent` propio (`farmacia-jarvis/1.0`).
- Perfil persistente del vecino (nombre/RUT/dirección) separado de la memoria corta (12
  mensajes, TTL 7 días), para que "me llamo Pedro" no se pierda al recortar el historial.
- Fallback: `LLM_*` configura la voz y `CHAT_LLM_*` el chat; copia de la configuración NIM
  anterior en `/etc/jarvis/jarvis.env.bak-nim`.

### Resultado de la auditoría final (con esta configuración)

- Ambiente: **25/25 OK**.
- Batería de IA sin guion: **15/15 OK** (chat con OpenCode DeepSeek + herramientas reales).
- Voz (Deepgram real, contexto compacto): consulta con herramienta 6,0 s; reserva 8,1 s.
- Datos: planilla limpia (0 órdenes / 0 despachos / 0 bitácora).
- Paquete de integración: `integracion-farmacia-20261204i.tgz` (hash verificado).


## Estado final (08:50) · antes de la presentación

| Canal | Modelo en producción | Motivo |
|---|---|---|
| Chat Telegram | **OpenCode Go · `deepseek-v4.1-flash`** (DeepSeek V4.1 Flash 1017, reasoning low) | Pedido del equipo; 1,2–5,4 s por turno, 15/15 en batería |
| Voz (llamadas) | **NVIDIA NIM · `thinkingmachines/inkling-2-small`** | Modelo sin razonamiento: mejor latencia de turno y tool-calling fiable en Deepgram (super-vl y DeepSeek dieron SLOW_THINK de 15–45 s y riesgo de corte) |

- Prompt de voz **compacto** (hechos + memoria corta, sin foto del catálogo) para bajar TTFT;
  el stock se consulta con la herramienta.
- Prompt de conversación: reserva directa cuando ya están todos los datos, sin pedir
  confirmación extra, y sin repetir/parafrasear al vecino.
- El **preflight `--reiniciar`** deja: catálogo limpio, **memoria y perfil en blanco** (respaldo
  en `/var/lib/jarvis/backup/`) y Jarvis reiniciado.

Auditoría definitiva ejecutada con esta configuración: **25/25 ambiente**, **15/15 IA sin
guion**, **0 órdenes / 0 despachos / 0 bitácora**, memoria limpia. Paquete de integración
`integracion-farmacia-20261204j.tgz`.

---

## Auditoría profunda (09:20) · hallazgos y correcciones

### Corregido en esta pasada
1. **Perfil tomaba palabras de relleno como nombre** («llámame porfa» → nombre «Porfa»). Se
   agregó lista de exclusión (`perfil.py`) y se reinició con memoria/perfil en blanco.
2. **Prompt de voz mencionaba «el CATÁLOGO de abajo» aunque el contexto de voz no incluía la
   foto** (para bajar latencia). Se corrigió a «cuando el CATÁLOGO esté en el contexto, úsalo;
   si no, consulta con las herramientas».
3. **Túnel Cloudflare sin uso** seguía corriendo (el bot determinístico está desactivado y n8n
   se consume por localhost). Se detuvo el contenedor para reducir superficie de exposición.
4. **Paquete de integración desactualizado** (previo al ACK de 407 y al cambio de proveedor).
   Se regeneró limpio como `integracion-farmacia-20261204k.tgz`, moviendo los anteriores a
   `/opt/jarvis/paquetes-historicos/`.
5. **Documentación desactualizada** (decía NIM super-vl/inkling). Actualizada en este archivo y
   en `docs/integracion-jarvis.md`.

### Hallazgo principal de voz: límite de ~32 s (corregido en código, pendiente prueba real)
- Captura SIP: el proxy **retransmite cada ~4 s un 407 del INVITE previo a la autenticación**
  porque el UAC nunca lo ACKea; a los ~32 s el proxy cierra la llamada con BYE.
- Se implementó el **ACK de respuestas finales no-2xx estales** (`_ack_stale_challenge`, RFC
  3261 §13.2.2.4/17.1.1.3) en `voice/sip_transport.py`.
- **Pendiente:** una llamada real de >60 s para confirmar que ya no hay corte.

### Otros hallazgos (no bloqueantes)
- **Puerto UDP 5060 expuesto a Internet**: se ven intentos de escaneo y llamadas entrantes
  rechazadas («From does not match»). Endurecer NSG post-demo.
- **Secretos heredados en el contenedor n8n**: `NVIDIA_API_KEY`, `NVIDIA_MODEL`,
  `GEMINI_API_KEY`, `GEMINI_MODEL` ya no se usan; remover al recrear el contenedor post-demo.
- **US-17** (router determinístico, activo pero sin webhook registrado) mantiene una rama
  experimental que llama a NVIDIA NIM (hoy caído); no afecta porque el bot no recibe tráfico.
- **Release v0.1.0 sin assets adjuntos** (solo tag); el paquete de integración queda en la VM.
- Reinicios de `jarvis.service` terminan con SIGKILL por timeout de parada (cosmético; sin
  avisos al usuario porque `OnFailure` está desactivado).
- **Datos y ejecuciones**: planilla 0/0/0, 16 productos, **1.211 ejecuciones n8n, 0 errores**.
- **Dependencias externas**: OpenCode Go (mensual 75 % usado por pruebas, cuota suficiente),
  Deepgram con saldo, SIP gratuito con límite de llamada (a corregir con el ACK).

## Causa definitiva del corte a los ~32 s (captura SIP)

La captura del diálogo mostró el BYE enviado por el proxy con:

```
BYE sip:40.78.177.181:5060 SIP/2.0
Reason: SIP;cause=408;text="no ACK received"
```

y, justo después de nuestro ACK del `200 OK`, un **`482 Loop Detected`**. Diagnóstico: aiosipua
0.7.1 **no arma el route set del UAC con los `Record-Route` de la respuesta** (RFC 3261 §12.1.2);
el ACK del 200 OK salía sin `Route`, el proxy no podía enrutarlo al teléfono y, tras ~32 s,
cerraba la llamada con 408. Nuestro tope interno de duración no era la causa: es de **385 s**
(fórmula con tarifa USD 0,07/min y cap USD 0,50).

Correcciones en `voice/sip_transport.py`:
1. `install_stale_challenge_guard` + `_ack_stale_challenge`: ACK de 401/407 estales (RFC 3261
   §13.2.2.4), que antes quedaban sin ACK y el proxy retransmitía cada ~4 s.
2. `install_record_route_ack_fix`: el ACK de 2xx ahora lleva el **Route set** de los
   `Record-Route` de la respuesta (se usan las rutas `sip:` para UDP).

Pendiente de validar con una llamada real >60 s tras el reinicio de las 12:30 UTC.

## Fix final del ACK saliente + paciencia (12:44 UTC)

- Se detectó en captura que el ACK del 200 OK, aun con `Route`, usaba como `Request-URI` el AOR
  (`sip:jepple@sip.linphone.org`); RFC 3261 §13.2.2.4 exige el **Contact del par**
  (`sip:jepple@sip.linphone.org;gr=urn:uuid:...`). Flexisip respondía `482 Loop Detected` y el
  teléfono nunca veía el ACK → `BYE 408 no ACK received` a los ~32 s.
- Corregido en `voice/sip_transport.py` (el wrapper del ACK fija `remote_target` con el Contact
  del 200 OK además del `Route set`). Probado offline: `ACK uri=Contact` + `Route`.
- Mejora segura aplicada: `idle_timeout_s` 45 → **75 s** (más paciencia si el vecino piensa).
- Suite del agente: **453 passed, 1 skipped**.
- **Plan de demo de voz:** la llamada **entrante** (el presentador marca desde Linphone a
  `sip:jarvis-agent@sip.linphone.org`) está **validada >2 minutos** y no depende del fix del
  saliente. La saliente (`/callme`) queda como opción si se valida.
