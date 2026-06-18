# Resumen de comandos

```bash
# 1. Instalar Spec Kit
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git

# 2. Inicializar EN EL PROYECTO EXISTENTE (clave: --here)
specify init --here --integration claude
#   (si el directorio da problemas por no estar vacío: añade --force,
#    pero ten el proyecto en git antes)

# 3. Dentro de Claude Code, en orden:
#    /speckit.constitution   → PROMPT 1 (fotografía tus reglas actuales)
#    /speckit.specify        → PROMPT 2 (el qué y el porqué)
#    /speckit.clarify        → resolver ambigüedades (quality gate)
#    /speckit.plan           → PROMPT 3 (el cómo, respetando la constitución)
#    /speckit.analyze        → validación cruzada (quality gate)
#    /speckit.tasks          → PROMPT 4 (tareas ordenadas)
#    /speckit.implement      → PROMPT 5 (a ejecutar)

# 4. Verificar que no se ha roto nada
pytest -q
grep -rn "db.session" app/views/*.py | wc -l   # debe seguir siendo 0
git diff --stat
```

## Comprobaciones previas del proyecto (antes de empezar)

```bash
# Todos los tests pasan
pytest -q

# Las vistas NO tocan la base de datos (patrón Repository)
grep -rn "db.session" app/views/*.py | wc -l   # debe ser 0
```
