# Intro a Google ADK — Casos de uso y patrones

Material de estudio derivado del análisis de `ADK_Tutorial0/` (tutorial de **Google ADK**, `google-adk>=2.8.0`). Acá se segmenta cada caso de uso en su propio documento dentro de [`docs/`](docs/), con objetivo, arquitectura, código clave, cómo correrlo, pruebas sugeridas y puntos a tener en cuenta.

> El código original vive en `../../ADK_Tutorial0/` y **no se modifica**. Esta carpeta es documentación.

## Índice

| Doc | Caso de uso | Patrón de arquitectura | Mecanismo ADK clave |
|---|---|---|---|
| [00 — Setup](docs/00_setup.md) | Instalación, auth, cómo correr | — | `adk run`, `adk web`, `.env` |
| [01 — Tools](docs/01_tools_agent.md) | Agente que decide usar funciones | Agente único + tools | `tools=[fn]`, docstring como prompt |
| [02 — Salida estructurada](docs/02_structured_output.md) | Clasificar y orientar a un usuario | Pipeline tipado de 2 agentes | `output_schema`, `output_key`, `SequentialAgent` |
| [03 — Sesiones y estado](docs/03_sessions_and_state.md) | Personalizar el agente con datos del usuario | Agente con contexto inyectado | `InMemorySessionService`, `Runner`, `{var}` |
| [04 — Multi-modelo](docs/04_multi_model.md) | Generar posts para varias redes | Secuencial + paralelo, modelos mixtos | `ParallelAgent`, `LiteLlm`, `google_search` |
| [05 — Callbacks](docs/05_callbacks.md) | Logging, sanitización, validación, cache | Hooks de ciclo de vida | `before/after_{agent,model,tool}_callback` |
| [06 — Pipeline de marketing](docs/06_marketing_pipeline.md) | Brief de campaña completo | Pipeline secuencial de 5 agentes | estado compartido entre agentes |
| [07 — Conceptos y gotchas](docs/07_conceptos_y_gotchas.md) | Glosario, errores conocidos, mejoras, qué falta | — | — |

## Ruta de aprendizaje sugerida

```
01 Tools ─► 02 Structured output ─► 03 Sesiones ─► 04 Multi-modelo ─► 05 Callbacks ─► 06 Pipeline
 (1 agente)   (2 agentes, schema)    (estado manual)  (paralelo, LiteLLM)  (hooks)      (integrador)
```

## Idea central

El **estado de sesión es el bus de datos** entre agentes: un agente escribe con `output_key`, el siguiente lee con `{placeholder}` en su `instruction`. La orquestación (`SequentialAgent`, `ParallelAgent`) la resuelve ADK; no hay lógica de control escrita a mano.

## Elegir un patrón

| Necesito… | Usar |
|---|---|
| Que un LLM llame funciones o APIs | Agente + `tools` (01) |
| Salida JSON garantizada | `output_schema` (02) |
| Pasos dependientes uno tras otro | `SequentialAgent` (02, 06) |
| Pasos independientes a la vez | `ParallelAgent` (04) |
| Datos del usuario en el prompt | `state` de sesión + `{var}` (03) |
| Usar otro proveedor/modelo | `LiteLlm` (04) |
| Interceptar, validar o auditar el flujo | callbacks (05) |
