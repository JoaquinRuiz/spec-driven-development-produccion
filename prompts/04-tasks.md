# PROMPT 4 — Tasks

**Comando:** `/speckit.tasks`

Convertimos el plan en tareas concretas y ordenadas. No lleva un prompt extenso: el propio
comando descompone el plan en tareas pequeñas, ordenadas por dependencias y testeables de
forma independiente.

---

```
/speckit.tasks
```

---

**Resultado:** `tasks.md` con la lista ordenada respetando las capas del proyecto:

1. El modelo `Comment` y la relación en `Task`.
2. El `CommentRepository` con sus type hints.
3. Las vistas y su registro.
4. Los tests (`tests/test_comments.py` y los tests del repositorio en
   `tests/test_repositories.py`).

Cada tarea es lo bastante pequeña como para que el agente la ejecute sin perderse. Las que
se pueden ejecutar en paralelo van marcadas con `[P]`.
