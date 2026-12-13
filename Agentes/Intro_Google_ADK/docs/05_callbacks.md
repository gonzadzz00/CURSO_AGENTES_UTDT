# 05 — Callbacks del ciclo de vida

**Fuente:** `ADK_Tutorial0/agents_and_callbacks/` (5 sub-ejemplos) · **Nivel:** intermedio-avanzado

## Qué son
Puntos de enganche para **interceptar y modificar** el comportamiento de un agente sin tocar su prompt. Se pasan como argumentos del `Agent`.

```
 ┌ before_agent ┐
 │   ┌ before_model ─► LLM ─► after_model ┐
 │   │                                     │   (repite por cada llamada al modelo)
 │   └ before_tool ─► TOOL ─► after_tool ──┘
 └ after_agent ─┘
```

## Contrato de retorno (la regla más importante)

| Callback | Devuelve `None` | Devuelve un valor |
|---|---|---|
| `before_agent` | sigue normal | `types.Content` → **salta** el agente y usa eso como respuesta |
| `before_model` | sigue al LLM | `LlmResponse` → **salta** la llamada al LLM |
| `after_model` | usa la respuesta original | `LlmResponse` → **reemplaza** la respuesta |
| `before_tool` | ejecuta la tool | `dict` → **salta** la tool y usa ese dict como resultado |
| `after_tool` | usa el resultado original | `dict` → **reemplaza** el resultado |

También se puede **mutar** el objeto recibido (`llm_request`, `args`) en lugar de devolver algo.

## Los 5 ejemplos

| # | Carpeta | Callback | Caso de uso |
|---|---|---|---|
| 1 | `example_01_agent_lifecycle_logging` | `before/after_agent` | Observabilidad: log con `session_id`, nº de interacción y duración |
| 2 | `example_02_model_input_sanitization` | `before_model` | Seguridad: redactar PII (tarjetas, SSN) antes de que llegue al LLM |
| 3 | `example_03_model_response_enchancement` | `after_model` | Enriquecer respuesta: extraer datos de vuelo con regex y agregar links |
| 4 | `example_04_tool_arg_validation_modification` | `before_tool` | Validar y normalizar args de una tool (fecha, "morning" → "10:00") |
| 5 | `example_05_tool_response_transformation_caching` | `before_tool` + `after_tool` | Cache con TTL de 10 s + formateo de la respuesta de la tool |

### 1. Logging de ciclo de vida
Escribe en `callback_context.state`: `session_id`, `interaction_start_time`, `request_counter`. En `after_agent` calcula la duración. Es el único probado de punta a punta en el tutorial.
Probar: varios mensajes seguidos y observar `Interaction #N` y `Duration` en consola.

### 2. Sanitización de input
Busca el último mensaje `role == "user"` en `llm_request.contents`, aplica regex (`CREDIT_CARD`, `SSN`) y reemplaza por `[REDACTED PII]`. El modelo nunca ve el dato original.
Probar: "Mi tarjeta es 1234-5678-9012-3456, ¿qué es un bono?".

### 3. Enriquecimiento de respuesta
Hace `deepcopy` de la respuesta, extrae `flight/origin/destination/date` con regex, lo guarda en `state["extracted_flight_info"]` y agrega un resumen y links (refund policy, baggage allowance).
Probar: "Reservame el vuelo de Londres a París" / "¿Cuál es la política de reembolso?".

### 4. Validación de argumentos
Si la fecha no es `YYYY-MM-DD` o falta, **bloquea la tool** devolviendo un dict de error (el LLM lo ve como resultado y reintenta/pregunta). Reemplaza "afternoon"/"morning" por `14:00`/`10:00` mutando `args`.
Probar: fecha mal formateada, y "mañana a la tarde".

### 5. Cache + transformación
- `before_tool`: arma una clave (`tool_amount_FROM_TO`); si hay entrada fresca (< 10 s) devuelve el cache (la tool **no se ejecuta**); si expiró la borra.
- `after_tool`: guarda el resultado en `state["app_cache"]` y devuelve `{"raw_details", "result_summary"}` legible.
Probar: repetir la misma conversión en menos de 10 s (se ve `[CACHE DEBUG] Using FRESH CACHED`) y luego pasados 10 s.

## Cómo correr
```bash
cd agents_and_callbacks/example_01_agent_lifecycle_logging   # o el que corresponda
cp .env.example .env
adk web
```
O desde la raíz con `adk web` (requiere `google-adk>=2.8.0`); aparecen como `agents_and_callbacks.example_0N_...`. Usar **multi-turno**: algunos efectos (cache) solo se ven en el 2.º mensaje.

## Casos de uso reales de cada hook
- **before_agent**: autenticación/autorización, rate limiting, métricas.
- **before_model**: PII, guardrails de input, inyectar contexto, bloquear temas.
- **after_model**: moderación de salida, formateo, extracción de datos.
- **before_tool**: validación, permisos, confirmación humana, cache.
- **after_tool**: normalizar APIs heterogéneas, ocultar campos, auditar.

## Bugs y fragilidades conocidas (para no copiarlas)
- **Ej. 3**: asume `parts[0].text` siempre es texto; si la respuesta es un `function_call`, `.text` es `None` y `.lower()` falla.
- **Ej. 4**: `args.get("time", "").lower()` falla si el modelo manda `time=None`.
- **Ej. 2**: solo procesa `parts[0]`; la regex de SSN da falsos positivos con cualquier número de 9 dígitos; no cubre otras partes ni historial previo.
- **Ej. 5**: el instruction pide mirar `error_message` pero la clave real es `result_summary`; el cache vive en el estado de **sesión** (no es global); las tuplas se serializan como listas.
- Los ejemplos 2 a 5 **no fueron probados** interacción por interacción en el tutorial original.
