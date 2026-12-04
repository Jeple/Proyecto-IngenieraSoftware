# Informe de entregables · Sprint 2 (Entrega 2)

**Proyecto:** Sistema de Inteligencia Artificial Omnicanal para la Farmacia Comunitaria de Peñalolén · TICS331, Sección 2 · Grupo 10
**Repositorio:** <https://github.com/Jeple/Proyecto-IngenieraSoftware> · **Rama de referencia:** `main` en `87249ad` (PR #32 fusionado el 15-nov-2026)
**Tablero:** [GitHub Project #6](https://github.com/users/Jeple/projects/6/views/1) · **Entrega:** WebC, domingo 15-nov-2026, 23:30
**Fecha de este documento:** 15-nov-2026 · **Estado:** borrador para revisión del equipo

> **Aviso de datos.** Todos los datos, RUT, direcciones, mensajes, recetas y capturas de este documento son sintéticos. Los reportes automáticos enmascaran los `chat_id`. No se incluye ningún token ni secreto.

---

## 0. Resumen de cumplimiento

| # | Entregable de la rúbrica | Documento o evidencia | Estado |
|---|---|---|---|
| 1 | Documento de alcance firmado por el stakeholder | PDF firmado (se sube a WebC; no se versiona) | ⚠️ Verificar firma visible (ver §1) |
| 2 | Backlog actualizado y priorizado | §2 de este informe · [`backlog-actualizado.md`](backlog-actualizado.md) | ✅ |
| 3 | Evidencia del avance del tablero | §3 · [`evidencia-tablero.md`](evidencia-tablero.md) | ⚠️ Faltan capturas antes/después y mover tarjetas |
| 4 | Diagrama de secuencia de las principales funcionalidades | §4 · [`diagramas/`](diagramas/) | ✅ |
| 5 | Justificación de las principales decisiones de diseño | §5 · [`decisiones-diseno.md`](decisiones-diseno.md) | ✅ |
| 6 | Enlace al repositorio y evidencia de control de configuración | §6 · [`control-configuracion.md`](control-configuracion.md) | ⚠️ Falta tag final y commit de evidencia |
| 7 | Diagrama de secuencia y de componentes | §7 · [`componentes.puml`](diagramas/componentes.puml), [`despliegue.puml`](diagramas/despliegue.puml) | ✅ |
| 8 | Decisiones de diseño | §5 | ✅ |
| 9 | Atributos de calidad (ISO/IEC 25010) | §8 · [`calidad-iso25010.md`](calidad-iso25010.md) | ✅ con salvedades |
| 10 | Estrategia de pruebas | §9 · [`estrategia-pruebas.md`](estrategia-pruebas.md) | ✅ |
| 11 | Plan de pruebas de aceptación y 1.ª evidencia de pruebas unitarias | §10 · [`plan-pruebas-aceptacion.md`](../plan-pruebas-aceptacion.md) | ⚠️ Faltan capturas y execution id |
| 12 | Matriz de riesgos de seguridad | §11 · [`matriz-riesgos-seguridad.md`](matriz-riesgos-seguridad.md) | ⚠️ Corregir RS-15 |
| 13 | Backlog actualizado (repetido en la rúbrica) | Mismo que el 2 | ✅ |
| — | Video del Sprint (máx. 5 min) | Guion en [`guion-video-sprint-2.md`](../guion-video-sprint-2.md) | ❌ Pendiente de subir (en grabación) |

---

## 1. Documento de alcance firmado

- El documento «Definición y validación del alcance», Grupo 10, es un PDF de cinco páginas. La página 5 (§5 «Revisión y validación») contiene:
  - Estado marcado: **Aprobado** (marca de verificación en la primera casilla).
  - Observaciones del docente / stakeholder: **«Sin observaciones»**.
  - Ajustes acordados: **«Cambios desarrollados de acuerdo a lo solicitado»**.
  - Fecha de revisión: **13/11/2026**.
- **Lo que no contiene:** el campo «Validado por» está vacío (no aparece nombre) y el campo de firma (`Signature2`) no tiene firma ni trazo; es solo el marcador vacío de Acrobat. No hay firma digital.
- Si la copia impresa que firmaron a mano tiene firma, el PDF no la incluye. Antes de subirlo a WebC: escanear la página 5 firmada y reemplazar el PDF, o completar el campo «Validado por» y firmar el PDF digitalmente.
- No se versiona en el repositorio público (contiene datos de la contraparte). Se sube a WebC. En el repositorio basta una nota con fecha, firmante y hash SHA-256 del archivo (`7c084196…fb851c`).

---

## 2. Backlog actualizado y priorizado

Fuente completa: [`backlog-actualizado.md`](backlog-actualizado.md) (reconciliación de numeraciones, backlog priorizado, DoD, velocidad y trazabilidad HU → requerimiento → workflow → prueba).

Historias del alcance firmado (MoSCoW) y su estado al cierre:

| ID | Historia | Prioridad | Workflow | Pruebas | Estado |
|---|---|---|---|---|---|
| US-04 | Consulta de stock y precio con nombre mal escrito | Must | `US-04-consulta-stock.json` | `test-fuzzy-match`, `test-router` | Implementada; CA-01 a CA-03 pasan |
| US-05 | Reserva con código `#FAR-XXXX` | Must | `US-05-reserva.json` | `test-reserva` (79) | Implementada; CA-04 a CA-06 pasan |
| US-06 | Estado por RUT o código, solo desde el chat titular | Must | `US-06-trazabilidad.json` | `test-trazabilidad` (18) | Implementada; CA-07 pasa; CA-08 pendiente desde segundo teléfono |
| US-09 | Foto de receta por el chat, plazo 12 h | Must | `US-09-recetas-telegram.json` | `test-recetas-telegram` (28) | Implementada; CA-12 y CA-13 probados a mano |
| US-10 | Liberación de reservas sin receta a las 12 h | Must | `US-10-cron-expiracion.json` | `test-cron-expiracion` (13) | Implementada; CA-16 pasa |
| US-17 | Un único chat (router de intenciones) | Must | `US-17-router-telegram.json` | `test-router` (70) | Implementada; CA-09 a CA-11 pasan |
| US-20 | Aprobación o rechazo de receta por el farmacéutico | Must | `US-20-aprobacion-recetas.json` | `test-aprobacion` (19) | Implementada; CA-14 y CA-15 pasan |
| US-22 | Despacho «en ruta» / «entregado» por el personal | Should | `US-22-despacho-personal.json` | `test-despacho` (38) | Implementada; CA-17 y CA-18 pasan |
| US-21 | Alertas y aviso ante fallos | Should (operación) | `US-21-alertas-errores.json` | `test-alertas` (10) | Implementada; CA-19 pasa |
| US-13 | Reservas simultáneas sin sobreventa | Must (Sprint 3) | Todos los que escriben inventario | Concurrencia (5 reservas) | Parcial: 0 sobreventas con 5; falta carga de 20 |
| US-14 | Sin consejo clínico | Must (Sprint 3) | Reglas en US-17 | `test-router` (bloque 3) | Parcial: reglas implementadas; falta revisión farmacéutica |
| US-08 | Agente telefónico de voz | Won't (fuera del semestre) | — | — | Fuera de alcance firmado |
| US-11 | App del conductor con hora estimada (OSRM) | Won't (fuera del semestre) | — | — | Reemplazada por US-22 |
| #24 | Canal WhatsApp | Won't (trabajo futuro) | — | — | Fuera de alcance firmado |

Próximas prioridades (Sprint 3, según el alcance firmado): US-13 con 20 reservas simultáneas, US-14 con revisión farmacéutica, US-15 demo final; deudas: escrituras sin transacción (US-05, US-20, US-22), caché del catálogo y cobertura de nodos Code al 90 %.

---

## 3. Evidencia del avance del tablero

Fuente: [`evidencia-tablero.md`](evidencia-tablero.md).

**Limitación verificada.** El token de `gh` no tiene el scope `read:project`, así que el tablero no se puede leer ni modificar por API. Los issues sí se pueden gestionar por API.

| Issue | Historia | Estado del issue | Estado en el tablero |
|---|---|---|---|
| #3, #4, #5 | US-01, US-02, US-03 | Cerrados | Done |
| #6 | US-04 | Cerrado (comentario de merge) | Por confirmar en la UI |
| #7, #8 | US-05, US-06 | Abiertos | Mover a Done tras verificación |
| #9 | US-07 | Cerrado (no planificado) | Cerrado |
| #10 | US-08 (voz) | Cerrado + `fuera-de-alcance` | Cerrado |
| #11, #12 | US-09, US-10 | Abiertos | Mover a Done tras verificación |
| #13 | US-11 | Cerrado + `fuera-de-alcance` | Cerrado |
| #14 | US-12 (informe y video) | Abierto | In Progress |
| #15, #16, #17 | US-13, US-14, US-15 | Abiertos (Sprint 3) | Sprint 3 |
| #18 | US-20 | Abierto | Mover a Done tras verificación |
| #19 | T-01 | Cerrado | Mover a Done tras verificación |
| #20 | US-21 | Abierto | Mover a Done tras verificación |
| #21 | T-02 (E2E) | Abierto | In Review |
| #24 | WhatsApp | Abierto + `wont-este-semestre` | Backlog |
| #28 | US-17 (creado 15-nov) | Abierto | In Review (Sprint 2) |
| #29 | US-22 (creado 15-nov) | Abierto | In Review (Sprint 2) |

**Pendiente para cerrar la evidencia del tablero:**
1. Capturar el tablero **antes** (`tablero-antes.png`) y **después** (`tablero-despues.png`) con el filtro de la iteración Sprint 2.
2. Mover a Done lo fusionado y verificado.
3. Renombrar las iteraciones: Sprint 0 (Inception), Sprint 1 (hasta 16-oct), Sprint 2 (hasta 15-nov), Sprint 3 (hasta el examen).
4. Adjuntar ambas capturas en el informe.

---

## 4. Diagramas de secuencia de las principales funcionalidades

Fuentes PlantUML en [`diagramas/`](diagramas/) y exportados PNG/SVG en [`diagramas/exportados/`](diagramas/exportados/):

| Funcionalidad | Fuente | Exportado |
|---|---|---|
| Consulta de stock (US-04) | [`secuencia-consulta.puml`](diagramas/secuencia-consulta.puml) | [PNG](diagramas/exportados/secuencia-consulta.png) |
| Reserva (US-05) | [`secuencia-reserva.puml`](diagramas/secuencia-reserva.puml) | [PNG](diagramas/exportados/secuencia-reserva.png) |
| Trazabilidad por RUT o código (US-06) | [`secuencia-trazabilidad.puml`](diagramas/secuencia-trazabilidad.puml) | [PNG](diagramas/exportados/secuencia-trazabilidad.png) |
| Receta y aprobación (US-09, US-20) | [`secuencia-receta-aprobacion.puml`](diagramas/secuencia-receta-aprobacion.puml) | [PNG](diagramas/exportados/secuencia-receta-aprobacion.png) |
| Expiración a 12 h (US-10) | [`secuencia-expiracion.puml`](diagramas/secuencia-expiracion.puml) | [PNG](diagramas/exportados/secuencia-expiracion.png) |
| Despacho por el personal (US-22) | [`secuencia-despacho.puml`](diagramas/secuencia-despacho.puml) | [PNG](diagramas/exportados/secuencia-despacho.png) |

Además, el diagrama de estados del pedido está en [`estados-pedido.puml`](diagramas/estados-pedido.puml) (7 estados y 8 transiciones autorizadas, descritos en [`docs/ciclo-vida-pedido.md`](../ciclo-vida-pedido.md)).

---

## 5. Justificación de las decisiones de diseño

Registro completo en [`decisiones-diseno.md`](decisiones-diseno.md) (ADR-01 a ADR-13, con contexto, alternativas y consecuencias). Resumen de las decisiones principales:

| ADR | Decisión | Motivo principal |
|---|---|---|
| ADR-01 | n8n como orquestador y Google Sheets como base de datos | Costo $0 (RNF-05) y operación sin ERP SAP |
| ADR-02 | Telegram como canal del prototipo | Gratuito y sin verificación; WhatsApp Business exige cuenta verificada y cobra mensajes iniciados por la farmacia |
| ADR-03 | Búsqueda difusa determinista; ningún LLM redacta respuestas | Cero productos inventados (R-02) |
| ADR-05 | Un único webhook con router de intenciones (US-17) | Un bot de Telegram admite un solo webhook; menos superficie pública |
| ADR-06 | Reglas primero; LLM opcional solo para elegir una etiqueta | Latencia y control. El LLM es NVIDIA NIM (Gemini como alternativa) |
| ADR-07 | Serializar ejecuciones para no sobrevender (RNF-04) | Consistencia sobre latencia; verificación posterior a cada escritura |
| ADR-09 | Despacho marcado por el personal en lugar de la app del conductor | Cierra el ciclo del pedido sin OSRM ni app; alineado con el alcance firmado |
| ADR-13 | Recetas al Drive del responsable con OAuth2 | La cuenta de servicio tiene cuota 0 en Drive |

Hallazgo que motivó un cambio: la búsqueda original obtenía 0,457 para «hola, ¿hay pregavalina 75?» con umbral 0,72. El router normaliza saludos y muletillas antes de buscar (ADR-06).

Defecto de seguridad corregido antes de la fusión: **B-01**, inyección de fórmulas en la dirección de despacho. Se neutralizan los prefijos `= + - @` y se escribe con `RAW` (commit `2c7aec8`).

---

## 6. Enlace al repositorio y control de configuración

- **Repositorio:** <https://github.com/Jeple/Proyecto-IngenieraSoftware> (público).
- **Rama principal:** `main` en `87249ad`, con el PR #32 (LLM NVIDIA NIM y reservas en lenguaje natural) fusionado.
- **Pull requests fusionados del Sprint 2:** #25 (Sprint 1 + 2), #26 (router, despacho, entorno local), #27 (checklist), #30 (paquete de cierre), #31 (criterio Done) y #32.
- **Tags publicados:** `v0.1-sprint1` → `7eb9462`; `v0.2-sprint2` → `9bf1fde`.
- **CI:** `validate-json` e `integracion-n8n` en verde en el PR #32.
- **Detalle:** [`control-configuracion.md`](control-configuracion.md) (estrategia de ramas, líneas base y CHANGELOG).

**Pendiente del control de configuración:**
1. Crear un **tag nuevo** que apunte a `87249ad` (por ejemplo `v0.3-entrega2`). **No mover** `v0.2-sprint2`, que ya está publicado y apunta a otro commit.
2. Actualizar `control-configuracion.md` con el hash final, el PR y el tag.
3. Commitear la evidencia de la última corrida de pruebas (`docs/evidencia/pruebas-unitarias/2026-11-16-01-37-*`) o excluirla de forma explícita.
4. Revisar los cambios sin commitear en `scripts/test-router.mjs` y `workflows/US-17-router-telegram.json` antes de cualquier commit (no se identificó su autor en esta revisión).
5. Proteger `main` (PR obligatorio y checks `validate-json` e `integracion-n8n`). Hoy no tiene protección.

---

## 7. Diagrama de secuencia y diagrama de componentes

- **Componentes:** [`componentes.puml`](diagramas/componentes.puml) (+ [PNG](diagramas/exportados/componentes.png)). Muestra el canal Telegram, el webhook único, el router, los subflujos, Google Sheets, Google Drive y el LLM opcional.
- **Despliegue:** [`despliegue.puml`](diagramas/despliegue.puml) (+ [PNG](diagramas/exportados/despliegue.png)). Muestra n8n en Docker en `127.0.0.1`, el túnel rápido de Cloudflare y los servicios externos.
- **Secuencias:** ver §4.

---

## 8. Atributos de calidad (ISO/IEC 25010)

Fuente: [`calidad-iso25010.md`](calidad-iso25010.md). Resultados principales:

| Métrica | Meta | Resultado | Salvedad |
|---|---|---|---|
| Q1 Exactitud de la búsqueda | ≥ 98 % | 100 % (50/50) con router; 80 % sin normalización | Set propio y sintético |
| Q2 Productos inventados | 0 | 0 | — |
| Q3 Sobreventas | 0 | 0 (5 reservas sobre stock 3) | Carga de 20 reservas pendiente (US-13) |
| Q4 Historias Must con CA cumplidos | 100 % | 21/21 casos CA pasan | Las capturas y los execution id aún no existen; CA-08 falta desde un segundo teléfono |
| Q5 Mensajes sin secreto procesados | 0 | 0 | — |
| Q6 Fugas de titularidad | 0 | 0 en pruebas y en el E2E | CA-08 con segundo chat simulado |
| Q7 Secretos en el repositorio | 0 | 0 | — |
| Q8 Transiciones con actor | 100 % | Verificado en CA-14 y en la receta real | Falta contar el 100 % de la hoja |
| Q9 Latencia del router (sin planilla) | p95 < 2,5 s | p95 313 ms en serie; 2.788 ms con 10 simultáneos | — |
| Q10 Latencia de consulta con planilla real | p95 < 2,5 s | p95 2.110 ms (CA-21) | Escrituras de 5 a 20 s, sin meta en el Inception |
| Q11 Mensajes no entendidos | ≤ 10 % | 5 % (1/20) | Set propio |
| Q12 Consultas resueltas sin intervención humana | ≥ 70 % | No medido | Requiere usuarios reales |
| Q13 Fallas silenciosas | 0 | 0 | — |
| Q14 Pruebas en verde | 100 % | 413/413 | — |
| Q15 Nodos Code con pruebas | ≥ 90 % | 19/23 (83 %) | **Bajo la meta**; los 4 nodos de US-10 quedan para Sprint 3 |
| Q16 Instalabilidad | ≤ 30 min | No cronometrado con cuentas nuevas | Pendiente |

**Corrección que debe aplicarse a la tabla Q4 y al guion:** «21/21» debe decirse como «21 casos pasan; las capturas y los execution id están pendientes».

---

## 9. Estrategia de pruebas

Fuente: [`estrategia-pruebas.md`](estrategia-pruebas.md). Pirámide de pruebas adaptada:

| Nivel | Qué prueba | Herramienta | Cantidad | Resultado |
|---|---|---|---|---|
| Unitario | Funciones de los nodos Code | `scripts/test-*.mjs` | 413 en 14 suites | 413/413 |
| Contrato | Parsers reales del router frente a los subflujos | `test-router.mjs` | 70 | Pasa |
| Estructural de workflows | Reglas estáticas (secretos, referencias, versiones) | `test-workflows-n8n.mjs` | 39 | Pasa |
| Integración | n8n 2.44.2 real con Telegram simulado | `scripts/local/prueba-integracion.mjs` | 14 casos | 14/14 |
| Aceptación (E2E) | Bot real, planilla real y Drive real | `scripts/local/e2e.mjs` | 17 automáticos + casos manuales | 17/17 automáticos; receta probada a mano |
| Rendimiento | Latencia y concurrencia | `medir-latencia.mjs`, `prueba-concurrencia.mjs` | p95 y sobreventa | Cumple |
| Seguridad | Secretos y datos reales | `check_secrets.sh` (CI) | — | OK |

**Criterios de entrada y salida:** definidos en [`estrategia-pruebas.md`](estrategia-pruebas.md) §4. Un defecto crítico (sobreventa, dato inventado, fuga de datos o consejo clínico) impide la salida.

**Defectos encontrados por la integración** (sección 6 de la estrategia): D-13 a D-18 y B-01. El más grave: los nodos Code usaban `process.env`, que n8n 2.x no expone, así que ningún mensaje se procesaba. Las pruebas unitarias no lo detectaron; la integración con n8n real sí.

---

## 10. Plan de pruebas de aceptación y 1.ª evidencia de pruebas unitarias

### 10.1 Plan de aceptación

Fuente: [`plan-pruebas-aceptacion.md`](../plan-pruebas-aceptacion.md) (21 casos, CA-01 a CA-21).

| Estado al 9-nov | Casos |
|---|---|
| Pasa automático (E2E, 17/17) | CA-01, CA-02, CA-03, CA-04, CA-05, CA-06, CA-07, CA-08, CA-09, CA-10, CA-11, CA-14, CA-15, CA-16, CA-17, CA-18, CA-19 |
| Pasa a mano con el camino real | CA-12, CA-13 (receta) |
| Medidos | CA-20 (concurrencia), CA-21 (latencia) |

**Pendiente antes de la entrega:**
- Capturas `cap-02` a `cap-19`, `cap-n8n`, `cap-bitacora`, `cap-ci` (guía en [`kit-capturas-aceptacion.md`](kit-capturas-aceptacion.md)).
- Execution id de n8n para cada caso (columna de la tabla §3 del plan).
- CA-08 repetido desde un segundo teléfono real, con captura.

### 10.2 Primera evidencia de pruebas unitarias

| Fecha | Resumen | Log |
|---|---|---|
| 9-nov-2026, 22:21 | 413/413, 14 suites | [`resumen`](../evidencia/pruebas-unitarias/2026-11-09-22-21-resumen.md) · [`log`](../evidencia/pruebas-unitarias/2026-11-09-22-21-log.txt) |
| 15-nov-2026, 17:27 (post-fix B-01) | 413/413 | [`resumen`](../evidencia/pruebas-unitarias/2026-11-15-17-27-resumen.md) · [`log`](../evidencia/pruebas-unitarias/2026-11-15-17-27-log.txt) |
| 16-nov-2026, 01:37 (UTC; 15-nov 22:37 local) | 413/413, 14 suites | [`resumen`](../evidencia/pruebas-unitarias/2026-11-16-01-37-resumen.md) · [`log`](../evidencia/pruebas-unitarias/2026-11-16-01-37-log.txt) |

Otras evidencias: integración [`integracion-2026-11-09-22-16.json`](../evidencia/integracion/integracion-2026-11-09-22-16.json); E2E [`e2e-2026-11-09-22-10.md`](../evidencia/e2e/e2e-2026-11-09-22-10.md); latencia [`latencia-e2e-2026-11-09-22-06.json`](../evidencia/rendimiento/latencia-e2e-2026-11-09-22-06.json); concurrencia [`concurrencia-2026-11-09-22-07.json`](../evidencia/rendimiento/concurrencia-2026-11-09-22-07.json).

---

## 11. Matriz de riesgos de seguridad

Fuentes: [`matriz-riesgos-seguridad.md`](matriz-riesgos-seguridad.md) y [`matriz-riesgos-seguridad.xlsx`](matriz-riesgos-seguridad.xlsx). Metodología STRIDE con probabilidad × impacto, inherente y residual, 18 riesgos (RS-01 a RS-18).

| Riesgo | Descripción | Inherente | Residual | Control principal |
|---|---|---|---|---|
| RS-09 | Sobreventa por reservas simultáneas | 20 Crítico | 10 Alto | Ejecuciones serializadas; verificación tras escribir |
| RS-01 | Updates falsos al webhook | 16 Crítico | 4 Bajo | Secreto validado en router y subflujos |
| RS-14 | Cuota de Google Sheets (HTTP 429) | 16 Crítico | 9 Medio | Lecturas una vez; reintentos; alertas |
| RS-04 | Filtración de foto de receta | 15 Crítico | 10 Alto | Carpeta privada; enlace solo al farmacéutico |
| RS-05 | Secretos en el repositorio | 15 Crítico | 5 Medio | `.gitignore`; `check_secrets.sh` en CI |
| RS-17 | Consejo clínico o urgencia no derivada | 15 Crítico | 10 Alto | Reglas clínicas antes de cualquier intención |
| RS-03 | Consulta de pedido ajeno | 12 Alto | 4 Bajo | Titularidad por chat |
| RS-02 | Comandos de personal desde chat ajeno | 12 Alto | 4 Bajo | Lista blanca de `chat_id` |
| RS-10 | Edición manual de la planilla | 12 Alto | 8 Medio | Acceso restringido; historial de versiones |
| RS-18 | Tratamiento de datos sin base legal (Ley 19.628 y 21.719) | 12 Alto | 8 Medio | Solo datos sintéticos; minimización |

**Correcciones pendientes:**
- **RS-15** (editor de n8n expuesto por el túnel rápido): debe aclarar que el túnel rápido expone el editor hasta crear el usuario local, y añadir ese control. Aplicar en `.md` y en `.xlsx`.
- **RS-14** (cuota de Sheets): el texto dice «materializado en el E2E del 9-nov», lo que se debe mantener como evidencia.

---

## 12. Pendientes para la entrega

| Prioridad | Pendiente | Responsable sugerido | Bloquea la entrega |
|---|---|---|---|
| 1 | Subir a WebC: informe PDF, alcance firmado PDF, enlace del video y enlace del repositorio | Juan Pablo | Sí |
| 1 | Grabar y subir el video (≤ 5 min, no listado) | Todos (graba Julián) | Sí |
| 2 | Verificar que la firma del alcance esté visible en el PDF | Juan Pablo | Sí |
| 2 | Tag nuevo sobre `87249ad` y actualizar `control-configuracion.md` | Julián | No |
| 2 | Capturas de aceptación y execution id | Antonio + Javier | No (evidencia exigida) |
| 2 | Capturas del tablero antes/después y tarjetas a Done | Javier | No (evidencia exigida) |
| 2 | CA-08 desde un segundo teléfono | Antonio | No |
| 3 | Corrección de RS-15 y del «21/21» | Responsable de calidad | No |
| 3 | Proteger `main` | Julián | No |

---

## 13. Anexo: verificación rápida

```bash
git log --oneline -3                       # debe mostrar 87249ad
git tag -l                                 # v0.1-sprint1, v0.2-sprint2
node scripts/correr-pruebas.mjs            # 413/413
bash scripts/check_secrets.sh              # OK
node scripts/local/prueba-integracion.mjs --n 20   # 14/14 (requiere Docker)
```
