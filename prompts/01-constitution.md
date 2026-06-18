# PROMPT 1 — Constitución

**Comando:** `/speckit.constitution`

Aquí *fotografiamos* las reglas que el proyecto ya tiene de facto. No inventamos reglas
nuevas: documentamos como ley las convenciones existentes (patrón Repository, type hints,
tests sagrados, URLs estables, stack congelado, serialización coherente). El agente lee el
código antes de escribir nada.

> En el vídeo, el agente detecta que en realidad hay **98 tests, no 57**. No se fía de lo
> que le dices: lee el proyecto y corrige el dato antes de escribir la constitución. Eso es
> exactamente lo que queremos.

---

```
/speckit.constitution

Crea la constitución de este proyecto existente, TaskFlow, una API REST en
Flask que YA está en producción. No estamos inventando reglas nuevas: estamos
documentando como ley las convenciones que el proyecto ya sigue. Analiza el
código antes de escribir nada.

Principios NO negociables (MUST):

1. PATRÓN REPOSITORY OBLIGATORIO. Toda la persistencia vive en
   app/repositories/. Las vistas (app/views/) NUNCA importan ni usan
   db.session ni hacen queries de SQLAlchemy. Una vista solo: recibe el
   request, valida la entrada, llama al repositorio y serializa la respuesta.

2. TYPE HINTS COMPLETOS en todos los métodos de los repositorios: parámetros
   tipados y return type explícito, usando Optional donde corresponda y los
   tipos de los modelos, nunca Any.

3. LOS 57 TESTS EXISTENTES SON SAGRADOS. No se modifican bajo ningún concepto.
   Cualquier cambio debe dejar los 57 tests pasando exactamente igual.

4. NO ROMPER LA API PÚBLICA. No se cambian las URLs existentes, ni los métodos
   HTTP, ni el formato de las respuestas JSON ya existentes. Las features
   nuevas añaden endpoints, no modifican los actuales.

5. STACK CONGELADO. Flask 3.1, Flask-SQLAlchemy, Marshmallow, pytest y SQLite.
   No se añaden dependencias nuevas sin justificación explícita.

6. SERIALIZACIÓN COHERENTE. La serialización a JSON se hace con funciones
   _serialize_* dentro de la vista, igual que el resto del proyecto.

7. TODA FEATURE NUEVA TRAE SUS TESTS. Tests de endpoint (vía HTTP) y, si crea
   un repositorio, tests unitarios del repositorio en tests/test_repositories.py.

Escribe la constitución reflejando estos principios y la arquitectura real
que encuentres en el código.
```

---

**Resultado:** `.specify/memory/constitution.md`

A partir de ahora, cada vez que el agente planifique o implemente algo, pasará por un
**Constitution Check**: una verificación de que lo que va a hacer no viola ninguno de estos
principios. Si quisiera meter una query en una vista, la constitución se lo prohíbe.
