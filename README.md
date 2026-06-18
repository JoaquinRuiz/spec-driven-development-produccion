# SDD en producción: añade una feature con IA sin romper nada

Prompts y comandos del tercer vídeo de la serie **Spec-Driven Development** del canal
*IA para desarrolladores* (Joaquín Ruiz).

📺 **Vídeo del tutorial:** _(próximamente — añade aquí el enlace de YouTube)_

> ¿Tienes un proyecto que ya está en producción, con tests y usuarios, pero con **cero
> especificaciones**, y quieres seguir desarrollando con IA usando Spec-Driven Development?
> No es tarde, y no hace falta reescribir nada. Aquí tienes el flujo completo, paso a paso,
> con todos los prompts listos para copiar.

## El escenario

Trabajamos sobre **TaskFlow**: una API REST de gestión de tareas hecha con Flask,
SQLAlchemy y Marshmallow. Ya está en producción, tiene **98 tests en verde** y unas
convenciones claras:

- **Patrón Repository**: toda la lógica de base de datos vive en `app/repositories/`.
  Las vistas (`app/views/`) **nunca** tocan `db.session`.
- **Type hints completos** en todos los métodos de los repositorios.
- **URLs y respuestas JSON estables**: la API pública no se rompe.

El cliente pide una feature nueva: **añadir comentarios a las tareas**. El objetivo es
hacerlo con IA (Claude Code) **sin romper nada** y **respetando las convenciones que el
proyecto ya tiene de facto**.

## La idea clave

Cuando metes SDD en un proyecto que ya existe, la **constitución no inventa reglas
nuevas**: *fotografía* las reglas que el proyecto ya sigue. A partir de ahí, el agente
está obligado a moverse dentro de esos raíles gracias al **Constitution Check** en cada
fase de planificación e implementación.

## El flujo

```
specify init --here        →  instalar Spec Kit en el proyecto existente
/speckit.constitution      →  PROMPT 1 — fotografía tus reglas actuales
/speckit.specify           →  PROMPT 2 — el qué y el porqué (sin detalles técnicos)
/speckit.clarify           →  quality gate: resolver ambigüedades
/speckit.plan              →  PROMPT 3 — el cómo, respetando la constitución
/speckit.analyze           →  quality gate: validación cruzada constitución/spec/plan
/speckit.tasks             →  PROMPT 4 — tareas ordenadas por dependencias
/speckit.implement         →  PROMPT 5 — a ejecutar
pytest -q                  →  verificar que no se ha roto nada
```

## Los prompts

| # | Comando | Prompt |
|---|---------|--------|
| 1 | `/speckit.constitution` | [prompts/01-constitution.md](prompts/01-constitution.md) |
| 2 | `/speckit.specify` | [prompts/02-specify.md](prompts/02-specify.md) |
| 3 | `/speckit.plan` | [prompts/03-plan.md](prompts/03-plan.md) |
| 4 | `/speckit.tasks` | [prompts/04-tasks.md](prompts/04-tasks.md) |
| 5 | `/speckit.implement` | [prompts/05-implement.md](prompts/05-implement.md) |

Resumen de todos los comandos del vídeo en [COMANDOS.md](COMANDOS.md).

## La serie

1. **Introducción a SDD**: qué es, por qué tratamos las especificaciones como código de
   primera clase, y en qué se diferencia del vibe coding.
2. **Proyecto desde cero con SDD**: el flujo completo (constitución, spec, plan, tasks,
   implement) arrancando con la hoja en blanco.
3. **SDD en producción** (este vídeo): meter SDD en un proyecto que arrancó sin él, sin
   romper nada de lo que ya funciona.

---

> **Nota honesta:** los nombres exactos de los archivos que genere el agente (p. ej. el
> sufijo numérico de `specs/###-...`) pueden variar. Lo importante es el flujo, no el número.

---

## 📚 Mis libros sobre IA en Amazon

Si quieres dejar de tratar a estos modelos como una caja negra mágica y entender **de
verdad** qué pasa por dentro, estos son mis libros:

- 📙 **El motor de la Inteligencia Artificial** — https://amzn.eu/d/083CTN3U
- 📘 **Programar con Inteligencia Artificial** — https://amzn.eu/d/eK4f73N
- 📙 **Explora la Inteligencia Artificial** — https://amzn.eu/d/dSwYhue

→ Todos los enlaces aquí: **https://jokiruiz.com/libros**
