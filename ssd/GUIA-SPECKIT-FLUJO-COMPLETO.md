# Guía: Flujo completo de spec-kit para una feature SDD

> Referencia práctica para iniciar y completar el ciclo SDD usando spec-kit + GitHub Copilot en este proyecto.
> Ejemplo concreto: `SDD-pbi-33517-func-14189-TestNuevosDF2028.md`

---

## Pre-requisitos

- spec-kit ya instalado en el proyecto (`uvx specify ...` disponible, carpeta `.specify/` presente)
- Copilot habilitado en VS Code con los agentes spec-kit cargados (`.github/agents/`)
- Estar en la rama de feature correcta (convención: `p<numero>---fxuLegacy--<descripcion>`)

---

## Flujo completo paso a paso

### Paso 0 — Crear la rama de feature

```bash
git checkout -b p33517---fxuLegacy--ClaseBaseParaTestNuevosDF2028
```

### Paso 1 — Crear la especificación (`spec.md`)

**Comando en Copilot Chat:**

```chat
@workspace /speckit.specify

Basate en el documento docs/SDD-pbi-33517-func-14189-TestNuevosDF2028.md
para crear la especificación de la feature FxuTestCaseDF2028.
```

**Comando para invocar directamente al agente activo en Copilot Chat:**

```chat
@speckit.specify

Basate en el documento docs/SDD-pbi-33517-func-14189-TestNuevosDF2028.md
para crear la especificación de la feature FxuTestCaseDF2028.
```

- Copilot lee el SDD y genera `specs/NNN-nombre/spec.md`
- El `spec.md` describe **qué** debe hacer el sistema (sin decisiones técnicas)
- **Revisar:** que las User Stories, RF y CE del SDD estén reflejados correctamente
- Si hay ambigüedades → ejecutar `speckit.clarify` antes de continuar

> **Gate de revisión:** Leer el `spec.md` generado. Si algo está mal o falta contexto,
> corregirlo a mano antes de continuar al plan.

---

### Paso 2 (opcional) — Clarificar ambigüedades (`speckit.clarify`)

Solo si el spec quedó con áreas grises. Copilot hace preguntas estructuradas.

```
@workspace /speckit.clarify
```

Responder las preguntas en el chat. Copilot actualiza el `spec.md`.

---

### Paso 3 — Crear el plan de implementación (`plan.md`)

```
@workspace /speckit.plan
```

Genera:
- `specs/NNN/plan.md` — diseño técnico: clases, métodos, flujo
- `specs/NNN/research.md` — análisis de código existente relevante
- `specs/NNN/data-model.md` — estructuras de datos (si aplica)

> **Gate de revisión:** Verificar que el plan sea coherente con la arquitectura VFP del proyecto
> (encoding Windows-1252, herencia VFP, convenciones del framework). Ajustar si hace falta.

---

### Paso 4 (opcional) — Checklist de calidad (`speckit.checklist`)

```
@workspace /speckit.checklist
```

Genera una lista de verificación sobre completitud y consistencia del spec y el plan.
Útil para detectar huecos antes de generar las tareas.

---

### Paso 5 — Generar tareas (`tasks.md`)

```
@workspace /speckit.tasks
```

Genera `specs/NNN/tasks.md` con tareas ordenadas por dependencia, cada una con:
- ID único
- Descripción concisa
- Archivos a crear/modificar
- Criterio de completitud

> **Gate de revisión:** Verificar que las tareas respeten el orden de prioridad del SDD
> (US-1 antes de US-2, US-2 antes de US-3) y que no haya tareas que mezclen VFP y no-VFP.

---

### Paso 6 (opcional) — Análisis de consistencia (`speckit.analyze`)

```
@workspace /speckit.analyze
```

Cruza `spec.md`, `plan.md` y `tasks.md` buscando inconsistencias o brechas.
Ejecutar antes de implementar si el plan fue complejo.

---

### Paso 7 — Implementar (`speckit.implement`)

```
@workspace /speckit.implement
```

Copilot ejecuta las tareas de `tasks.md` una por una:
1. Marca la tarea como en progreso
2. Crea o modifica los archivos necesarios
3. Marca la tarea como completada

> **Regla crítica para archivos `.prg`:** Los archivos VFP usan encoding Windows-1252.
> Si Copilot necesita crear o modificar `.prg`, **verificar** que use el método Python con bytes
> (ver instrucción `vfp-encoding.instructions.md`). Nunca crear `.prg` como UTF-8.

---

### Paso 8 — Verificar y cerrar

1. Ejecutar `dovfp test` y confirmar que los nuevos tests pasan
2. Confirmar que los tests legacy existentes siguen pasando (CE-003 del SDD)
3. Revisar `git diff --stat` — en archivos `.prg` no deben aparecer deletions masivas
4. Commit y PR hacia `develop`

---

## Estructura de carpetas que genera spec-kit

```
specs/
  NNN-nombre-de-la-feature/
    spec.md          ← qué debe hacer (Paso 1)
    plan.md          ← cómo hacerlo (Paso 3)
    research.md      ← análisis de código existente (Paso 3)
    data-model.md    ← estructuras de datos (Paso 3, si aplica)
    tasks.md         ← lista de tareas ejecutables (Paso 5)
    contracts/       ← interfaces/contratos (Paso 3, si aplica)
```

---

## Referencia rápida de comandos

| Paso | Comando Copilot | Genera |
|------|----------------|--------|
| 1 | `/speckit.specify` | `spec.md` |
| 2 | `/speckit.clarify` | actualiza `spec.md` |
| 3 | `/speckit.plan` | `plan.md`, `research.md`, `data-model.md` |
| 4 | `/speckit.checklist` | checklist en chat |
| 5 | `/speckit.tasks` | `tasks.md` |
| 6 | `/speckit.analyze` | reporte en chat |
| 7 | `/speckit.implement` | código fuente |

---

## Notas específicas para este proyecto (VFP)

- **Encoding:** todos los `.prg` son Windows-1252. Ver [vfp-encoding.instructions.md](../.github/instructions/vfp-encoding.instructions.md)
- **Tests heredan de** `FxuTestCaseLegacy` (legacy) o de la nueva `FxuTestCaseDF2028` (DF2028)
- **Compilar:** `dovfp build` antes de ejecutar tests
- **Ejecutar tests:** `dovfp test`
- **SDD de referencia:** [SDD-pbi-33517-func-14189-TestNuevosDF2028.md](SDD-pbi-33517-func-14189-TestNuevosDF2028.md)
