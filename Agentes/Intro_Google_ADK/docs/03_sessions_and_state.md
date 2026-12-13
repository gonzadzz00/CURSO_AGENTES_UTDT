# 03 — Sesiones y estado

**Fuente:** `ADK_Tutorial0/sessions_and_agents/` · **Nivel:** intermedio

## Caso de uso
Un agente que conoce el nombre y las preferencias de publicación del usuario (formato de posts de LinkedIn e Instagram) **sin que se los repita en cada mensaje**. Los datos se inyectan en el prompt desde el estado de sesión.

## Arquitectura

```
state = {user_name, user_post_preferences}
        │  create_session(state=...)
        ▼
InMemorySessionService ──► Runner(agent, session_service, app_name)
                              │ run_async(user_id, session_id, new_message)
                              ▼
                     PostAgent  (instruction con {user_name}, {user_post_preferences})
```

## Código clave

**Agente (`agent.py`)** — el estado se referencia con llaves:
```python
root_agent = Agent(
    name="PostAgent",
    model=os.environ.get("GOOGLE_GENAI_MODEL"),
    instruction="""... Name: {user_name}
    Post Preferences: {user_post_preferences}""",
)
```

**Runner manual (`run_agent_with_session.py`)**:
```python
session_service = InMemorySessionService()
session = await maybe_await(session_service.create_session(
    app_name=APP_NAME, user_id=USER_ID, session_id=SESSION_ID, state=state_context))

runner = Runner(agent=root_agent, session_service=session_service, app_name=APP_NAME)
async for event in runner.run_async(user_id=USER_ID, session_id=SESSION_ID, new_message=user_query):
    if event.is_final_response():
        print(event.content.parts[0].text)
```

## Conceptos
- **Session**: conversación identificada por `(app_name, user_id, session_id)`; contiene eventos y un `state` (dict).
- **SessionService**: dónde se guarda. `InMemorySessionService` vive en memoria (se pierde al terminar el proceso); existen alternativas persistentes para producción.
- **Runner**: ejecuta el agente contra una sesión. `adk run`/`adk web` lo hacen por vos; acá se arma a mano para controlar el estado inicial.
- **`{var}` en `instruction`**: ADK sustituye con `state["var"]`. Si la clave no existe, falla en runtime.
- **`event.is_final_response()`**: distingue la respuesta final de eventos intermedios (tool calls, etc.).
- Al final, `session.state` permite inspeccionar lo que quedó guardado.
- `maybe_await` es un helper de compatibilidad entre servicios de sesión sync y async.

## Cómo correr
```bash
cd sessions_and_agents
cp .env.example .env      # incluir GOOGLE_GENAI_MODEL
python run_agent_with_session.py
```
No funciona con `adk run`/`adk web` porque el estado inicial se arma en el script. Debe ejecutarse **desde su carpeta** (`from agent import root_agent`).

## Prueba incluida
Pregunta: "What does the user want at the beginning of the post?" → debería responder con la regla del *hook* de LinkedIn (≤ 60 caracteres) leída del estado.

## Cuándo usar este patrón
- Preferencias del usuario, perfil, rol, idioma.
- Contexto de negocio (tenant, plan, permisos) que no debería viajar en el mensaje.
- Separar **datos** (estado) de **comportamiento** (instruction).

## Puntos de atención
- Sin `GOOGLE_GENAI_MODEL` el modelo queda en `None`.
- `InMemorySessionService` no persiste entre ejecuciones.
- Como el estado se interpola en el prompt, **no meter datos sensibles** que no deban llegar al modelo.
