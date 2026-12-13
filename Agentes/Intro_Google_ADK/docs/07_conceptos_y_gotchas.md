# 07 — Conceptos, gotchas y qué falta

## Glosario

| Término | Significado |
|---|---|
| `Agent` / `LlmAgent` | Bloque básico: LLM + instruction + tools (+ callbacks, schemas) |
| `SequentialAgent` | Ejecuta `sub_agents` en orden, compartiendo estado |
| `ParallelAgent` | Ejecuta `sub_agents` a la vez, compartiendo estado |
| `output_key` | Clave del estado donde se guarda la respuesta final del agente |
| `output_schema` / `input_schema` | Modelo Pydantic que fuerza/valida la forma del JSON |
| `{var}` en `instruction` | Interpolación desde `state["var"]` |
| Session / State | Conversación y su diccionario de datos persistente |
| `Runner` | Ejecuta un agente sobre una sesión |
| `SessionService` | Almacenamiento de sesiones (`InMemorySessionService`: volátil) |
| Tool | Función Python que el LLM puede invocar; el docstring es parte del prompt |
| `LiteLlm` | Adaptador para usar otros proveedores de modelos |
| `CallbackContext` / `ToolContext` | Objetos con acceso a `state` dentro de callbacks |
| `adk run` / `adk web` | CLI para correr un agente / UI de desarrollo con trace y grafo |

## Convenciones de estructura de un agente en ADK
```
mi_agente/
├── __init__.py        # contiene: from . import agent
├── agent.py           # define root_agent
├── instructions.py    # (opcional) prompts
└── .env               # credenciales (no commitear; ver .gitignore)
```
`adk` descubre agentes buscando `root_agent` en cada carpeta.

## Gotchas
1. **Versión de ADK**: usar `>=2.8.0` (ver [00](00_setup.md)).
2. **Credenciales**: nunca dejar las Opciones A y B activas a la vez.
3. **`multi_model` solo funciona con Opción A**.
4. **`GOOGLE_GENAI_MODEL` sin definir** → `model=None` en `sessions_and_agents` y `multi_model`.
5. **`output_schema` y tools son incompatibles** en el mismo agente.
6. **`{var}` inexistente** en el instruction falla en ejecución.
7. **Nombres de modelos efímeros**: `gemini-3.5-flash-lite-lite` ya no está para cuentas nuevas.
8. **`ParallelAgent`**: usar `output_key` distintas por sub-agente.
9. **Callbacks que asumen `parts[0].text`**: pueden romper con tool calls (ver [05](05_callbacks.md)).
10. **`sessions_and_agents`** se ejecuta con Python desde su propia carpeta.

## Inconsistencias en la documentación original
- El README raíz dice "los tres a la vez" pero son seis módulos.
- Usa la ruta `ADK/Tutorial0`, que no existe en este repo (es `ADK_Tutorial0`).
- Referencia `../Tutorial1/`, ausente acá.
- Carpeta con typo: `example_03_model_response_enchancement`.
- Los READMEs de `agents_and_callbacks/*` quedaron en inglés.

## Qué NO cubre el tutorial (siguientes pasos para estudiar)
- `LoopAgent` (iterar hasta una condición, p. ej. refinar con un crítico).
- Delegación dinámica entre agentes (`sub_agents` en un `LlmAgent` + `transfer_to_agent`).
- Agentes como tools (`AgentTool`).
- `ToolContext` en tools (leer/escribir estado desde la propia tool).
- Memoria de largo plazo y servicios de sesión persistentes.
- Evaluación (`adk eval`) y tests de agentes.
- Despliegue (Agent Engine / Cloud Run) y observabilidad.
- Human-in-the-loop (confirmación antes de tools sensibles, posible vía `before_tool_callback`).

## Ideas de proyectos propios (para `Agentes/`)
- Pipeline que combine **tools + salida estructurada + callbacks de validación** (por ejemplo, un asistente que extrae datos de un texto, los valida con `before_tool` y responde con schema).
- Versión en **español** de `marketing_campaign_agent` con las instructions traducidas y probadas.
- Ejemplo con **`LoopAgent`**: redactor + crítico hasta aprobar.
- Mezcla de **modelos reales distintos** vía LiteLLM (no solo Gemini).
