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
