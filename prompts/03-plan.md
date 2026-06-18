# PROMPT 3 — Plan

**Comando:** `/speckit.plan`

El **cómo** técnico. Aquí la constitución revisa todo lo que pongamos: el plan tendrá que
respetar el patrón Repository sí o sí.

---

```
/speckit.plan

Diseña la implementación técnica de la feature de comentarios respetando
ESTRICTAMENTE la constitución del proyecto y la arquitectura existente:

- Nuevo modelo Comment en app/models/comment.py: campos id, body (Text, no
  vacío), task_id (FK a tasks), author_id (FK a users), created_at. Añade la
  relación en el modelo Task con cascade "all, delete-orphan" para que los
  comentarios se borren al borrar la tarea.
- Nuevo CommentRepository en app/repositories/comment_repository.py siguiendo
  EXACTAMENTE el mismo estilo que los repositorios existentes: métodos
  estáticos, type hints completos, toda la lógica de db.session aquí.
- Nuevo blueprint de vistas para comentarios, anidado bajo las tareas
  (rutas tipo /api/tasks/<task_id>/comments). La vista NO toca db.session:
  valida, llama al CommentRepository y serializa con una función
  _serialize_comment, igual que el resto.
- Regístralo todo donde corresponda (models/__init__, repositories/__init__,
  views/__init__) siguiendo el patrón actual.
- Plan de tests: tests/test_comments.py para los endpoints y tests del
  CommentRepository añadidos a tests/test_repositories.py.

No cambies modelos, schemas, vistas ni tests existentes. Antes de dar el plan
por bueno, revisa que no haya nada sobre-diseñado.
```

---

**Resultado:** `plan.md`

Al planificar, el agente vuelve a comprobar la constitución: *"la vista no puede tocar
`db.session`, así que la lógica va al repositorio"*. Él solito, porque se lo hemos escrito
como ley.

## Quality gate: `/speckit.analyze`

Antes de seguir, ejecuta `/speckit.analyze`. Hace una **validación cruzada** entre la
constitución, el spec y el plan para detectar incoherencias. Muy recomendable en producción.
