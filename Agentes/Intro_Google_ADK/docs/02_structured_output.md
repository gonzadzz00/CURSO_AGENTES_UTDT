# 02 — Salida estructurada y agentes encadenados

**Fuente:** `ADK_Tutorial0/structured_output/` · **Nivel:** intermedio

## Caso de uso
El usuario cuenta un problema personal (finanzas, estrés, alimentación…). Un primer agente lo **clasifica** y recomienda un tipo de profesional; un segundo arma una **orientación inicial** (explicación, preguntas, próximos pasos, disclaimer).

## Arquitectura

```
usuario
  │
  ▼
ProblemAnalyzerAgent ──output_schema=ProblemAnalysis──► state["problem_analysis_result"]
  │
  ▼
AdviceGeneratorAgent  (lee {problem_analysis_result})
  │   input_schema=ProblemAnalysis
  ▼   output_schema=ConsultationResp ──► state["final_consultation_response"]
```

Unidos por un `SequentialAgent`.

## Código clave

**El schema es el contrato:**
```python
class ProblemAnalysis(BaseModel):
    consultant_type: ConsultantTypeEnum      # Enum de 10 valores
    identified_issues_summary: str = Field(description="...")
```

**Salida forzada y guardada en el estado:**
```python
problem_analyzer_agent = LlmAgent(
    ..., output_schema=ProblemAnalysis, output_key="problem_analysis_result",
)
```

**El segundo agente consume el estado:**
```python
advice_generator_agent = LlmAgent(
    ..., instruction="... Based on the provided input {problem_analysis_result} ...",
    input_schema=ProblemAnalysis, output_schema=ConsultationResp,
    output_key="final_consultation_response",
)
root_agent = SequentialAgent(name="StructuredConsultationAgent",
                             sub_agents=[problem_analyzer_agent, advice_generator_agent])
```

## Conceptos
- `output_schema` obliga a JSON válido contra el modelo Pydantic. No hay que parsear texto libre.
- El `Enum` restringe valores: el modelo no puede inventar una categoría.
- `Field(description=...)` ayuda al modelo a completar cada campo.
- `output_key` persiste el resultado en el **estado de sesión**; `{clave}` en un `instruction` lo interpola.
- Un agente con `output_schema` **no puede usar tools** (limitación de ADK), por eso este patrón se reserva para pasos de "razonar y devolver datos".
- El prompt del 2.º agente incluye **guardrails de dominio** (no diagnosticar, no prescribir, no dar planes de dieta/inversión) y un disclaimer fijo: buen ejemplo de seguridad por instrucción.

## Cómo correr
```bash
adk run structured_output "no sé cómo organizar mis finanzas"
adk web      # muestra el JSON de cada paso y el grafo de 2 agentes
```

## Pruebas sugeridas
| Entrada | Resultado esperado |
|---|---|
| "no sé cómo organizar mis finanzas" | `financial_advisor` |
| "como muy mal y no tengo energía para hacer ejercicio" | `nutritionist` o `personal_trainer` |
| "no sé qué hacer con mi vida" | `general_helper` |

## Notas
- `input_schema` en el 2.º agente es sobre todo declarativo: la información real entra por la interpolación `{problem_analysis_result}`.
- Para dominios sensibles (salud mental), los guardrails por prompt no son garantía; agregar un `after_model_callback` de validación sería más robusto (ver [05 — Callbacks](05_callbacks.md)).
