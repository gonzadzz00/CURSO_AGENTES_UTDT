# 00 — Setup

## Instalación

```bash
cd ADK_Tutorial0
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Dependencias principales: `google-adk>=2.8.0` (trae el CLI `adk`), `google-genai`, `google-cloud-aiplatform[adk,agent_engines]`, `litellm`, `pydantic`, `requests`, `python-dotenv`.

> **La versión de `google-adk` importa.** Con `2.1.0`, `adk web` no serializa agentes con `LiteLlm` (error 500 en `multi_model`) y no descubre los sub-ejemplos anidados de `agents_and_callbacks/`. Se arregla con `pip install -U google-adk`.

## Autenticación (elegir UNA)

Cada ejemplo tiene un `.env.example`: copiarlo a `.env` en esa carpeta (`cp .env.example .env`).

**Opción A — Google AI Studio** (recomendada para arrancar)
```
GOOGLE_API_KEY=tu-api-key
GOOGLE_GENAI_USE_VERTEXAI=FALSE
```
Key gratis en https://aistudio.google.com/apikey. No requiere cuenta de GCP.

**Opción B — Vertex AI**
```bash
gcloud auth application-default login
gcloud config set project tu-project-id
```
```
GOOGLE_GENAI_USE_VERTEXAI=TRUE
GOOGLE_CLOUD_PROJECT=tu-project-id
GOOGLE_CLOUD_LOCATION=us-central1
```

⚠️ Dejar las dos opciones activas a la vez hace que gane la B y aparezca un error confuso con `tu-project-id`. Comentar la que no se use.

⚠️ `multi_model` **requiere la Opción A**: LiteLLM (`gemini/...`) autentica con `GOOGLE_API_KEY`, no con Vertex.

Variables adicionales según módulo:

| Variable | Usada por | Valor de ejemplo |
|---|---|---|
| `GOOGLE_GENAI_MODEL` | `sessions_and_agents`, `multi_model`, `marketing_campaign_agent` | `gemini-3.5-flash-lite` |
| `LITELLM_GEMINI_MODEL` | `multi_model` | `gemini/gemini-3.5-flash-lite` |

Si `GOOGLE_GENAI_MODEL` falta, `sessions_and_agents` y `multi_model` reciben `model=None` y fallan (solo `marketing_campaign_agent` tiene fallback).

## Cómo correr

Desde la raíz de `ADK_Tutorial0/`:

```bash
adk run tools_agent "¿qué hora es?"   # una consulta por consola
adk web                                # UI web en http://127.0.0.1:8000
```

`adk web` ofrece selector de ejemplo, chat con trace evento por evento y grafo de la estructura del agente (se resalta el sub-agente en ejecución).

Excepciones:
- `sessions_and_agents/` se corre con `python run_agent_with_session.py` (desde su carpeta, porque hace `from agent import root_agent`).
- `agents_and_callbacks/` son 5 apps independientes; en `adk web` aparecen como `agents_and_callbacks.example_0N_...`. Conviene `adk web` y no `adk run`, porque algunos efectos se ven recién en el segundo turno.

## Estado de pruebas del tutorial original

| Módulo | Probado |
|---|---|
| tools_agent, structured_output, marketing_campaign_agent | De punta a punta (Vertex AI) |
| sessions_and_agents | De punta a punta (Vertex AI) |
| multi_model | De punta a punta con AI Studio |
| agents_and_callbacks | Solo `example_01` corrido; los otros 4 solo importan sin error |
| Opción A en general | No verificada con key real salvo `multi_model` |
