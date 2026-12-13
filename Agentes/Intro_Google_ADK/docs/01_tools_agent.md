# 01 — Tools: agente que decide qué función usar

**Fuente:** `ADK_Tutorial0/tools_agent/` · **Nivel:** introductorio

## Caso de uso
Un asistente que consulta la fecha/hora actual y trae un usuario aleatorio de una API pública (`randomuser.me`). Es el ejemplo mínimo: un solo agente, sin orquestación.

## Arquitectura

```
usuario ─► Agent (LLM + instruction + tools) ─► decide ─┬─► get_current_date_and_time()
                                                        └─► get_randomuser_from_ramdomuserme()
```

## Código clave

```python
def get_current_date_and_time() -> dict:
    """Returns the current date and time in a dictionary format."""
    ...

root_agent = Agent(
    name="tools_agent",
    model="gemini-3.5-flash-lite",
    tools=[get_current_date_and_time, get_randomuser_from_ramdomuserme],
    instruction="...",
)
```

## Conceptos
- **Cualquier función Python es una tool**: se pasa en `tools=[...]`, sin decorador ni registro.
- **El docstring es parte del prompt.** El modelo lo lee para decidir *cuándo* llamar a la tool. Un docstring vago lleva al modelo a dudar o a inventar la respuesta.
- Los **type hints** y el bloque `Args:` del docstring definen los parámetros que el modelo puede pasar.
- El agente decide en cada turno si usa una tool, cuál y con qué argumentos; puede llamar varias en el mismo turno.
- `Agent` es alias de `LlmAgent`.

## Cómo correr
```bash
adk run tools_agent "¿qué hora es?"
adk web      # permite ver el trace: qué tool, con qué args, qué devolvió
```

## Pruebas sugeridas
- "¿Qué fecha es hoy?" → una tool
- "Dame un usuario random" → la otra tool
- "Decime la hora y de paso un usuario de prueba" → las dos en el mismo turno

## Puntos a mejorar (si se reutiliza el patrón)
- `requests.get` sin `timeout`: una API lenta cuelga el agente.
- Manejo de error pobre: devuelve un dict con `error` sin contexto.
- Imports dentro de las funciones y typo en el nombre (`ramdomuserme`); en código propio, importar arriba y nombrar bien, porque **el nombre de la función también lo lee el modelo**.
- Los datos personales de la API (email, teléfono) son sintéticos; con APIs reales habría que pensar privacidad.
