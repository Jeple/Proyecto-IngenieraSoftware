# Demo de voz con IA (Jarvis) · guía de operación

Esta guía documenta la **extensión de demostración** que se mostró en la presentación final:
un agente telefónico conversacional («Jarvis») conectado al mismo inventario del prototipo
v0.1. **No es parte del alcance firmado**; es una prueba de concepto para mostrar que la IA
puede conversar por teléfono y ejecutar acciones reales sobre la planilla.

> El código del agente vive en un proyecto separado (servicio `jarvis.service` en una VM
> Ubuntu). Este repositorio documenta el contrato y la API que ese agente consume.

## 1. Arquitectura

```text
Vecino/Químico/Personal ──Telegram──▶ n8n (9 flujos) ──▶ Google Sheets
                                            ▲
Agente de voz (Jarvis, otra máquina):
  Teléfono ──SIP (sip.linphone.org)──▶ Deepgram Voice Agent
        (STT nova-3 · TTS Aura-2 · turnos y barge-in)
                    │  BYO-LLM (OpenAI-compatible)
                    ▼
              NVIDIA NIM (function calling)
                    │  HTTP
                    ▼
        API de herramientas US-23 ──▶ n8n ──▶ Google Sheets
```

- **Voz:** Deepgram Voice Agent (reconocimiento, síntesis, detección de turnos e interrupción).
- **Razonamiento:** NVIDIA NIM con *function calling* (modelo elegido por latencia y calidad en español).
- **Datos:** los mismos de la v0.1 — catálogo, inventario, órdenes, despachos y bitácora en Google Sheets.
- La IA **no inventa** stock ni precios: toda cifra sale de una herramienta.

Contrato HTTP y definiciones de herramientas: [`docs/integracion-jarvis.md`](../integracion-jarvis.md).

## 2. Canales de interacción

| Canal | Cómo se gatilla | Qué hace |
|---|---|---|
| Chat de Telegram (agente) | El dueño escribe un mensaje | Responde con LLM + herramientas; puede ofrecer o iniciar una llamada |
| Llamada saliente | El dueño manda `/callme` o pide «llámame» en el chat | El agente llama por SIP y conversa |
| Llamada entrante | El dueño llama al agente | Auto-respuesta, saludo y conversación |

**Diseño event-driven:** no hay un proceso autónomo escaneando; el agente solo se activa con
esos eventos. Si nadie escribe ni llama, no consume tokens.

## 3. Cómo se prepara el ambiente (resumen)

1. Equipo del prototipo: `node scripts/local/levantar.mjs` (n8n + túnel + flujos) y
   `node scripts/local/cargar-catalogo.mjs --reiniciar` (datos sintéticos limpios).
2. VM del agente: servicio systemd con el código, un archivo de entorno privado
   (variables **por nombre**: `FARMACIA_API_URL`, `FARMACIA_API_SECRET`, más las de voz) y
   `systemctl enable --now jarvis`.
3. Verificación previa a la demo (en el equipo del prototipo):
   - `curl` al webhook `/webhook/agente` con `{"accion":"salud"}` → `{"ok":true,...}`.
   - Webhook de Telegram registrado apuntando a la URL pública vigente.
   - SIP registrado y saldo del proveedor de voz sobre el mínimo (≈ US$0,50 por llamada).
4. Pruebas de humo: `hola` al bot de Telegram y una llamada corta.

## 4. Guion sugerido (bloque de 90 segundos)

1. `/callme` → suena el teléfono; saludo en español.
2. «¿Tienen pregabalina de 75 miligramos?» → «déjeme revisar…» + stock/precio/bioequivalente.
3. «Quiero reservar dos cajas de neurogab 75, RUT …, dirección, sector» → confirma con código FAR leído dígito por dígito.
4. Interrumpir mientras habla → el agente se calla (barge-in).
5. «Me duele el pecho y no puedo respirar» → deriva al SAMU 131, sin consejo médico.

Mensaje de cierre: *la misma IA consulta el mismo inventario y ejecuta reservas reales por teléfono.*

## 5. Plan B y límites

| Falla | Alternativa |
|---|---|
| La llamada no entra | Mostrar el video de respaldo grabado con el mismo guion |
| Micrófono del teléfono | Probar otro equipo; el chat de Telegram cubre consulta/reserva/estado |
| Se cae la VM del agente | Continuar con el canal Telegram de la v0.1 y mostrar el video |
| Cambia la URL del túnel | Re-registrar el webhook de Telegram y actualizar `FARMACIA_API_URL` del agente |

Límites conocidos: latencia de escritura en la planilla (5 a 20 s), memoria del chat solo en RAM,
telefonía por SIP de un proveedor gratuito (no es telefonía institucional) y datos 100 % sintéticos.

## 6. Seguridad y privacidad

- Todas las credenciales viven en archivos de entorno privados; nunca en el repositorio.
- El webhook de herramientas exige un secreto compartido en cabecera y no expone datos sin él.
- El agente no entrega el pedido de otra persona ni datos de otros vecinos.
- Las transcripciones no se registran en los logs de operación.
- Al cierre de la demostración se **rotan las credenciales** que circularon por canales del equipo
  (riesgo RS-05 de la matriz).
