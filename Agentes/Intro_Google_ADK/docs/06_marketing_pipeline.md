# 06 — Pipeline de marketing (5 agentes en secuencia)

**Fuente:** `ADK_Tutorial0/marketing_campaign_agent/` · **Nivel:** integrador

## Caso de uso
A partir de una idea de producto, generar un **brief de campaña** completo: investigación de mercado, mensaje central, variantes de copy, conceptos visuales y documento final en Markdown.

## Arquitectura

```
idea de producto
   │
   ▼
MarketResearcher        (google_search)  ──► state["market_research_summary"]
   ▼
MessagingStrategist                      ──► state["key_messaging"]
   ▼
AdCopyWriter                             ──► state["ad_copy_variations"]
   ▼
VisualSuggester                          ──► state["visual_concepts"]
   ▼
CampaignBriefFormatter  (lee los 4 anteriores) ──► state["final_campaign_brief"]
```

## Estructura de archivos
- `agent.py`: define los 5 `LlmAgent` y el `SequentialAgent`.
- `instructions.py`: un prompt por agente, separado del código (buena práctica: prompts versionables y legibles).

## Código clave

```python
market_research_agent = LlmAgent(
    name="MarketResearcher", model=MODEL_NAME,
    instruction=MARKET_RESEARCH_INSTRUCTION,
    tools=[google_search], output_key="market_research_summary",
)
...
campaign_orchestrator = SequentialAgent(
    name="MarketingCampaignAssistant",
    sub_agents=[market_research_agent, messaging_strategist_agent,
                ad_copy_writer_agent, visual_suggester_agent, formatter_agent],
)
root_agent = campaign_orchestrator
```

Cómo se pasan la posta: cada instruction dice p. ej. *"Market research summary is available in state['market_research_summary']"*. Todos los agentes comparten la misma sesión, así que cada uno ve lo que escribieron los anteriores.

## Conceptos
- **Especialización**: cada agente hace una cosa; el prompt es corto y enfocado.
- **Un solo `tools` en todo el pipeline**: solo el primero necesita búsqueda.
- **Una entrada, una salida**: el usuario da la idea y recibe el brief; los pasos intermedios son internos.
- **`description` del orquestador**: acá recibe `CAMPAIGN_ORCHESTRATOR_INSTRUCTION`, que funciona como descripción, no como instruction.
- Tiene fallback de modelo: `os.environ.get("GOOGLE_GENAI_MODEL", "gemini-3.5-flash-lite")`.

## Cómo correr
```bash
cd marketing_campaign_agent && cp .env.example .env && cd ..
adk run marketing_campaign_agent "Campaña de lanzamiento para <producto/target>"
adk web      # el grafo resalta en verde el sub-agente activo
```
⏱️ 30–60 s: son 5 llamadas al LLM en cadena, una con búsqueda web.

Ejemplo probado: "Campaña de lanzamiento para una app de finanzas personales dirigida a jóvenes profesionales en Argentina" → brief con research, mensaje central, 2 tweets + 2 posts + 3 headlines y conceptos visuales.

## Limitaciones
- **Idioma**: los prompts están en inglés, y el brief sale mayormente en inglés aunque se consulte en español. Para respuestas en español hay que traducir las instructions y re-testear (o agregar una línea "respond in Spanish").
- **Latencia lineal**: ningún paso corre en paralelo. `AdCopyWriter` y `VisualSuggester` podrían depender solo de `key_messaging` y paralelizarse; hoy `VisualSuggester` necesita el copy, así que el orden es correcto.
- **Salida de texto libre** entre pasos: sin `output_schema`, un paso intermedio malformado propaga errores. Se podría tipar (ver [02](02_structured_output.md)).
- Sin manejo de errores ni reintentos si falla `google_search` o un paso.
