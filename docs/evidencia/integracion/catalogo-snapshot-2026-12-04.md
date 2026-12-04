# Evidencia · acción `catalogo` de la API del agente (US-23)

**Fecha:** 4 de diciembre de 2026, 01:20–01:23 (America/Santiago) · 04:20–04:23 UTC
**Autor:** subagente de ingeniería `catalogo-snapshot` (delegado por `lead`)
**Flujo probado:** `workflows/US-23-api-agente.json` — id `farmaciaUS23agen`, importado y **publicado/activo** en n8n.
**Entorno:** n8n 2.44.2 en el contenedor `farmacia-n8n` (`http://127.0.0.1:5678`), túnel Cloudflare
`https://discussing-devices-consecutive-offers.trycloudflare.com`, planilla sintética real:
16 medicamentos en `catalogo`/`inventario`, `ordenes` y `despachos` vacías (0 filas tras el
reinicio sintético del catálogo).
**Secreto:** `x-agente-secret` se leyó de `.env` y **no se imprimió**; en los comandos
reproducibles va como `$AGENTE_SECRETO` y en las cabeceras de esta evidencia se enmascara.

## Qué se agregó y cómo se publicó

- Acción nueva `catalogo` en el switch de `derivar_accion` de US-23 (las 4 acciones previas
  quedaron intactas).
- Rama propia dentro de US-23: `read_catalogo` (hoja `catalogo`, rango `A:I`) →
  `read_inventario` (hoja `inventario`, rango `A:E`) → `build_catalogo` (Code) →
  `responder_catalogo` (Respond to Webhook). Nodos de lectura copiados de
  `US-04-consulta-stock.json` con su credencial (`farmaciaGoogleSA`), `executeOnce`,
  `alwaysOutputData`, reintentos y salida de error → `armar_error_catalogo` (HTTP 200
  `ok:false` si la planilla falla).
- Importación solo de US-23 en el n8n en ejecución:
  `docker exec farmacia-n8n n8n import:workflow --input=...` (exige
  `Successfully imported 1 workflow`) y `n8n publish:workflow --id=farmaciaUS23agen`
  (exige `Publishing workflow with ID`). Luego `docker restart farmacia-n8n` (n8n listo
  en 12 s; webhook `/webhook/agente` registrado en 257 ms y `/webhook/telegram-bot` en 60 ms).
- Flujo verificado como **activo** tras el reinicio: `active: true`, 25 nodos.
- **Webhook de Telegram: no se re-registró.** Después del reinicio sigue apuntando a
  `https://discussing-devices-consecutive-offers.trycloudflare.com/webhook/telegram-bot`,
  que coincide con la URL vigente del túnel; `pending_update_count: 0`, sin
  `last_error_message`.

## Comandos y respuestas (verbatim)

### 1. `catalogo` sin secreto → HTTP 401

```bash
curl -s -X POST http://localhost:5678/webhook/agente \
  -H 'content-type: application/json' \
  -d '{"accion":"catalogo"}'
```

```json
{"ok":false,"error":"no autorizado"}
```

(HTTP 401 · 0.066449s)

### 2. `catalogo` con secreto → HTTP 200 (16 productos)

```bash
curl -s -X POST http://localhost:5678/webhook/agente \
  -H 'content-type: application/json' -H "x-agente-secret: ***" \
  -d '{"accion":"catalogo"}'
```

```json
{"ok":true,"accion":"catalogo","productos":[{"id":"MED-0001","nombre":"Pregalex","principio":"Pregabalina","dosis":"75 mg","precio":8990,"stock":0,"reservado":0},{"id":"MED-0002","nombre":"Neurogab","principio":"Pregabalina","dosis":"75 mg","precio":7490,"stock":65,"reservado":0},{"id":"MED-0003","nombre":"Pregalex","principio":"Pregabalina","dosis":"150 mg","precio":12990,"stock":96,"reservado":0},{"id":"MED-0004","nombre":"Neurogab","principio":"Pregabalina","dosis":"150 mg","precio":10990,"stock":101,"reservado":0},{"id":"MED-0005","nombre":"Somnia","principio":"Melatonina","dosis":"3 mg","precio":5990,"stock":39,"reservado":0},{"id":"MED-0006","nombre":"Melaton","principio":"Melatonina","dosis":"3 mg","precio":4990,"stock":45,"reservado":0},{"id":"MED-0007","nombre":"Vitalmax","principio":"Multivitamínico","dosis":"Adultos","precio":9990,"stock":42,"reservado":0},{"id":"MED-0008","nombre":"Multivit Plus","principio":"Multivitamínico","dosis":"Adultos","precio":8490,"stock":118,"reservado":0},{"id":"MED-0009","nombre":"Celoxib","principio":"Celecoxib","dosis":"200 mg","precio":7990,"stock":64,"reservado":0},{"id":"MED-0010","nombre":"Artrocel","principio":"Celecoxib","dosis":"200 mg","precio":6990,"stock":107,"reservado":0},{"id":"MED-0011","nombre":"Losarmed","principio":"Losartán","dosis":"50 mg","precio":4990,"stock":92,"reservado":0},{"id":"MED-0012","nombre":"Cardiosar","principio":"Losartán","dosis":"50 mg","precio":3990,"stock":90,"reservado":0},{"id":"MED-0013","nombre":"Esciprax","principio":"Escitalopram","dosis":"10 mg","precio":6490,"stock":112,"reservado":0},{"id":"MED-0014","nombre":"Lexamind","principio":"Escitalopram","dosis":"10 mg","precio":5490,"stock":120,"reservado":0},{"id":"MED-0015","nombre":"Esciprax","principio":"Escitalopram","dosis":"20 mg","precio":9490,"stock":90,"reservado":0},{"id":"MED-0016","nombre":"Lexamind","principio":"Escitalopram","dosis":"20 mg","precio":7990,"stock":69,"reservado":0}],"generado":"2026-12-04T04:21:50.438Z"}
```

(HTTP 200 · 1.688492s · 2005 bytes)

Verificaciones sobre la respuesta:

| Verificación | Resultado |
|---|---|
| `ok` / `accion` | `true` / `catalogo` ✔ |
| cantidad de productos | **16** ✔ |
| `MED-0001` stock | **0** ✔ (inventario: `stock_real 0` − `stock_reservado 0`) |
| `MED-0002` stock | **65** ✔ (> 0; `stock_real 65` − `stock_reservado 0`) |
| campos por producto | `id, nombre, principio, dosis, precio, stock, reservado` ✔ |
| `generado` | ISO 8601: `2026-12-04T04:21:50.438Z` ✔ |
| orden | por `id` ascendente (`MED-0001` … `MED-0016`) ✔ |
| envío por Telegram | **ninguno** (la rama solo lee Sheets y responde por webhook) ✔ |

Los 16 productos de esa respuesta:

| id | nombre | principio | dosis | precio | stock | reservado |
|---|---|---|---|---|---|---|
| `MED-0001` | Pregalex | Pregabalina | 75 mg | 8990 | 0 | 0 |
| `MED-0002` | Neurogab | Pregabalina | 75 mg | 7490 | 65 | 0 |
| `MED-0003` | Pregalex | Pregabalina | 150 mg | 12990 | 96 | 0 |
| `MED-0004` | Neurogab | Pregabalina | 150 mg | 10990 | 101 | 0 |
| `MED-0005` | Somnia | Melatonina | 3 mg | 5990 | 39 | 0 |
| `MED-0006` | Melaton | Melatonina | 3 mg | 4990 | 45 | 0 |
| `MED-0007` | Vitalmax | Multivitamínico | Adultos | 9990 | 42 | 0 |
| `MED-0008` | Multivit Plus | Multivitamínico | Adultos | 8490 | 118 | 0 |
| `MED-0009` | Celoxib | Celecoxib | 200 mg | 7990 | 64 | 0 |
| `MED-0010` | Artrocel | Celecoxib | 200 mg | 6990 | 107 | 0 |
| `MED-0011` | Losarmed | Losartán | 50 mg | 4990 | 92 | 0 |
| `MED-0012` | Cardiosar | Losartán | 50 mg | 3990 | 90 | 0 |
| `MED-0013` | Esciprax | Escitalopram | 10 mg | 6490 | 112 | 0 |
| `MED-0014` | Lexamind | Escitalopram | 10 mg | 5490 | 120 | 0 |
| `MED-0015` | Esciprax | Escitalopram | 20 mg | 9490 | 90 | 0 |
| `MED-0016` | Lexamind | Escitalopram | 20 mg | 7990 | 69 | 0 |

### 3. `salud` con secreto → HTTP 200

```bash
curl -s -X POST http://localhost:5678/webhook/agente \
  -H 'content-type: application/json' -H "x-agente-secret: ***" \
  -d '{"accion":"salud"}'
```

```json
{"ok":true,"servicio":"agente-farmacia","version":"v0.1"}
```

(HTTP 200 · 0.081742s)

### 4. `consulta` con secreto → HTTP 200

```bash
curl -s -X POST http://localhost:5678/webhook/agente \
  -H 'content-type: application/json' -H "x-agente-secret: ***" \
  -d '{"accion":"consulta","texto":"neurogab 75"}'
```

```json
{"ok":true,"accion":"consulta","reply":"Neurogab 75 mg — $7.490 c/u. Stock disponible: 65 unidades."}
```

(HTTP 200 · 2.602459s)

### 5. `estado` con secreto → HTTP 200

```bash
curl -s -X POST http://localhost:5678/webhook/agente \
  -H 'content-type: application/json' -H "x-agente-secret: ***" \
  -d '{"accion":"estado","texto":"#FAR-0001"}'
```

```json
{"ok":true,"accion":"estado","reply":"No encontré ese pedido. Revise el código #FAR-XXXX o su RUT e inténtelo de nuevo."}
```

(HTTP 200 · 2.819002s)

> La hoja `ordenes` tiene **0 filas** en este entorno (catálogo sintético recién
> reiniciado), por eso `#FAR-0001` no existe y la respuesta de negocio es «No encontré ese
> pedido». La acción se ejecutó correctamente (HTTP 200, `accion: "estado"`): el flujo de
> US-06 está operativo y responde igual que antes. `consulta` y `estado` sí envían su
> confirmación habitual por Telegram (comportamiento preexistente de US-04/US-06); la
> acción nueva `catalogo` no envía nada.

## Latencia (objetivo: `catalogo` < 4 s)

| Llamada | HTTP | Tiempo |
|---|---|---|
| `catalogo` sin secreto (401) | 401 | 0,066 s |
| `catalogo` con secreto (1.ª) | 200 | 1,688 s |
| `catalogo` con secreto (2.ª) | 200 | 1,588 s |
| `catalogo` con secreto (3.ª) | 200 | 1,739 s |
| `catalogo` con secreto (4.ª) | 200 | 1,920 s |
| `salud` | 200 | 0,082 s |
| `consulta` | 200 | 2,602 s |
| `estado` | 200 | 2,819 s |

`catalogo`: 1,588–1,920 s, promedio 1,734 s
(2 lecturas de Google Sheets, sin Telegram) → **cumple el objetivo < 4 s**.

## Pruebas automáticas

- `node scripts/test-workflows-n8n.mjs`: **46/46 PASS** (incluye las nuevas 6k–6m: lectura de
  catálogo+inventario con credencial, rama que termina en `responder_catalogo` sin Telegram y
  `validar_acceso` que acepta `catalogo` sin texto).
- `node scripts/correr-pruebas.mjs`: **429/429 PASS en 14 suites** (log
  `docs/evidencia/pruebas-unitarias/2026-12-04-04-23-log.txt`). El total subió de 426 a 429
  porque `test-workflows-n8n.mjs` agrega 3 verificaciones estáticas de la acción nueva
  (6k, 6l, 6m); no se quitó ninguna prueba.

## Cómo reproducir

1. `AGENTE_SECRETO=$(grep -E '^TELEGRAM_WEBHOOK_SECRET=' .env | cut -d= -f2-)`
2. `curl -s -X POST http://localhost:5678/webhook/agente -H 'content-type: application/json' -H "x-agente-secret: $AGENTE_SECRETO" -d '{"accion":"catalogo"}'`
3. Comparar con la respuesta verbatim de la sección 2: varía `generado` y el stock si hubo reservas.
