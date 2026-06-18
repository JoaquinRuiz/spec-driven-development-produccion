# PROMPT 2 — Specify

**Comando:** `/speckit.specify`

El **qué** y el **porqué** de la feature. Sin detalles técnicos todavía: nada de modelos,
nada de SQLAlchemy. Solo el comportamiento esperado y las reglas de negocio.

---

```
/speckit.specify

Quiero añadir comentarios a las tareas de TaskFlow.

Contexto de negocio: los equipos necesitan dejar notas y discutir el progreso
directamente sobre cada tarea, sin salir de la herramienta.

Comportamiento esperado:

- Un usuario puede añadir un comentario a una tarea existente. Un comentario
  tiene un autor (un usuario del sistema), pertenece a una tarea, tiene un
  cuerpo de texto y una fecha de creación.
- Se pueden listar todos los comentarios de una tarea, ordenados del más
  antiguo al más reciente.
- Se puede borrar un comentario concreto.

Reglas de negocio:

- No se puede comentar en una tarea que no existe (404).
- El autor del comentario debe ser un usuario existente; si no, error claro.
- El cuerpo del comentario no puede estar vacío.
- Si se borra una tarea, sus comentarios se borran con ella (no quedan
  comentarios huérfanos).
```

---

**Resultado:** `specs/###-comentarios-tareas/spec.md` con historias de usuario y criterios
de aceptación.

**Léelo siempre.** Aquí es donde corregimos malentendidos antes de que cuesten código.

## Quality gate: `/speckit.clarify`

Después de leer el spec, ejecuta `/speckit.clarify`. El agente te hace preguntas sobre las
zonas poco definidas del spec. En el vídeo, por ejemplo, pregunta:

- **¿Qué código devolver si el autor no existe?** → respuesta: `404`.
- **¿Qué representación JSON usar para el autor?** → respuesta: `id` y `username`.

Las envías, el agente refina el spec, y sigues con la cabeza tranquila.
