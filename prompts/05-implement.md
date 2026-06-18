# PROMPT 5 — Implement

**Comando:** `/speckit.implement`

El momento de la verdad. El agente implementa todas las tareas en orden, respetando la
constitución en cada paso.

---

```
/speckit.implement
```

---

El agente va ejecutando tarea por tarea: crea `comment.py`, crea el `CommentRepository`,
monta las vistas, las registra, escribe los tests... todo dentro de los raíles de la
constitución. Cuando termina, ejecuta toda la suite de tests y confirma que los tests
originales siguen pasando y que los nuevos tests de comentarios también pasan.

## Verificación — el momento que lo cambia todo

```bash
# 1. Toda la batería de tests: los 98 originales + los nuevos, todos en verde
pytest -q

# 2. ¿Las vistas siguen sin tocar la base de datos? Debe seguir siendo 0
grep -rn "db.session" app/views/*.py | wc -l

# 3. Ver qué ha cambiado
git diff --stat
```

**Resultado esperado:**

- Los **98 tests de siempre** en verde, sin tocar ni uno.
- Los **tests nuevos de comentarios** también en verde.
- `grep` de `db.session` en las vistas = **0**. Incluso la vista nueva de comentarios
  respeta el patrón Repository.

Esto es la diferencia entre soltarle *"hazme comentarios"* al agente y rezar, y darle un
marco donde solo puede hacerlo bien.
