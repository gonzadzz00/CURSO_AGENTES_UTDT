# 04 — Orquestación multi-modelo (secuencial + paralelo)

**Fuente:** `ADK_Tutorial0/multi_model/` · **Nivel:** intermedio-avanzado

## Caso de uso
Dado un tema, investigar en la web y generar **en paralelo** un post de LinkedIn y un guion de Instagram Reel, y fusionarlos en una salida única.

## Arquitectura

```
SequentialAgent "SocialMediaAgent"
 │
 ├─ 1. ResearchAgent (Gemini nativo + google_search) ──► state["research_summary"]
 │
 ├─ 2. ParallelAgent "PostsAgent"
 │      ├─ LinkedInPostsAgent        (LiteLlm) ──► state["linkedIn_post"]
 │      └─ InstagramReelScriptAgent  (LiteLlm) ──► state["instagram_reel_script"]
 │
 └─ 3. PostsMergerAgent (usa {linkedIn_post} y {instagram_reel_script})
```

## Código clave

```python
linkedInModel = LiteLlm(model=os.environ.get("LITELLM_GEMINI_MODEL"))

researchAgent = Agent(model=os.environ.get("GOOGLE_GENAI_MODEL"),
                      tools=[google_search], output_key="research_summary", ...)

postsAgent = ParallelAgent(sub_agents=[linkedInAgent, instagramAgent], name="PostsAgent")

root_agent = SequentialAgent(name="SocialMediaAgent",
                             sub_agents=[researchAgent, postsAgent, postsMergerAgent])
```

## Conceptos
- **`ParallelAgent`**: corre sus sub-agentes a la vez. Es seguro porque cada uno escribe en una **`output_key` distinta**; si dos escribieran la misma clave habría carrera.
- **`SequentialAgent` que contiene un `ParallelAgent`**: se componen libremente (fan-out / fan-in).
- **`LiteLlm`**: wrapper que permite usar otros proveedores (OpenAI, Anthropic, etc.) con la misma interfaz de agente. En el repo original LinkedIn usaba OpenAI e Instagram usaba Claude; acá ambos usan Gemini vía LiteLLM para no requerir otras keys, pero se conserva el patrón.
- **`google_search`**: tool nativa de Gemini (grounding). Funciona con modelos Gemini nativos.
- **Por qué mezclar modelos**: modelo fuerte para research, modelos baratos para redacción, o el mejor modelo para cada tarea.

## Cómo correr
```bash
cd multi_model
cp .env.example .env   # Opción A obligatoria (GOOGLE_API_KEY)
cd ..
adk run multi_model "el futuro de los agentes de IA"
adk web
```

Variables: `GOOGLE_GENAI_MODEL=gemini-3.5-flash-lite`, `LITELLM_GEMINI_MODEL=gemini/gemini-3.5-flash-lite`.

## Notas y riesgos
- **Requiere Opción A**: LiteLLM `gemini/` autentica con `GOOGLE_API_KEY`, no con Vertex.
- Los nombres de modelos cambian: `gemini-3.5-flash-lite-lite` dejó de estar disponible para cuentas nuevas de AI Studio. Si falla, actualizar `LITELLM_GEMINI_MODEL`.
- LinkedIn e Instagram mencionan `"research_summary"` en texto pero **no usan `{research_summary}`**: dependen del historial de conversación. Es más robusto interpolar explícitamente, como hace el Merger.
- `linkedInModel` e `instagramModel` son dos instancias idénticas; podría ser una sola, o modelos distintos para mostrar el valor real del patrón.
- Con la versión `2.1.0` de ADK, el panel de grafo falla con agentes `LiteLlm`.
