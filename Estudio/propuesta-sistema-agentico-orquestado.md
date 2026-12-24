# Sistema agéntico orquestado para desarrollo — Zoo Logic / Vesta

**Análisis y recomendación**
**Fecha:** 2026-11-15

---

## 1. Resumen ejecutivo

- **Usar solo herramientas de Anthropic (Claude Code nativo).** No hace falta LangGraph, CrewAI ni AG2. Claude Code ya trae lo que el esquema necesita: un orquestador (la sesión principal), subagentes con su propio modelo, skills que se cargan cuando se usan, hooks y workflows multiagente. Un framework externo obliga a pagar por token vía API y duplica lo que la herramienta ya hace.
- **Orquestador: Opus 5.5.** Fable 5.2 queda para los casos excepcionales, porque cuesta el doble. El orquestador **clasifica, delega y revisa**, pero no lee código en masa.
- **Delegación por niveles de complejidad (T0 a T3).** Cada nivel se asigna a un alias de modelo (`haiku`, `sonnet`, `opus`, `fable`) y no a un ID fijo. Así, cuando Anthropic saca un modelo nuevo, el sistema lo empieza a usar sin cambiar la configuración.
- **Configuración híbrida.** Un archivo declara qué nivel usa cada rol y la política de la empresa define qué modelos están habilitados. Un chequeo determinístico (`/modelos-check`) resuelve los fallbacks. **No conviene que el LLM decida en el momento qué modelos existen.**
- **El mayor ahorro no viene del ruteo, sino de achicar los agentes actuales.** Hoy cada subagente arranca cargando entre 10 k y 30 k tokens de instrucciones.

---

## 2. Punto de partida

### 2.1 Agentes existentes

Están en `c:\LinceV3\.claude\agents\` (ver [Unificado/README-agentes.md](Unificado/README-agentes.md) e [Especifico/Informe-agentes-unificados.md](Especifico/Informe-agentes-unificados.md)):

| Agente | Tamaño | Tokens aprox. de system prompt | Modelo |
|---|---|---|---|
| `auditor.md` | 39,8 KB | ~11 k | `sonnet` fijo |
| `developer.md` | 50,8 KB | ~14 k | `sonnet` fijo |
| `refactor.md` | 51,2 KB | ~14 k | `sonnet` fijo |
| `test-engineer.md` | 110,8 KB | ~30 k | `sonnet` fijo |

Consecuencias:

1. **Costo fijo alto por invocación.** Cualquier tarea de `test-engineer`, por chica que sea, paga ~30 k tokens de entrada antes de leer un solo archivo. Aproximadamente el 70–85 % de ese contenido corresponde a soluciones distintas de la activa.
2. **No hay ruteo.** Todo corre en Sonnet. Una búsqueda trivial paga lo mismo que un refactor complejo, y un diseño difícil no recibe un modelo más capaz.
3. El informe de unificación ya proponía **generar con un script un agente filtrado por solución**. Esa idea se reutiliza acá (§6).

### 2.2 Propuestas previas

- [gemini-code-SistemaAgenticoParaDesarrollo.md](../gemini-code-SistemaAgenticoParaDesarrollo.md): LangGraph como orquestador, más MCP y RAG.
- [PoC_AG2_Claude.md](../PoC_AG2_Claude.md): AG2 (AutoGen) con roles Analista, Arquitecto, Developer, Reviewer y Documentador.

Las dos parten de un supuesto que hoy ya no se cumple: que Claude es "solo un modelo" y que la orquestación hay que construirla afuera. Hoy **Claude Code es el orquestador**.

### 2.3 Modelos disponibles (noviembre 2026)

| Modelo | Alias en Claude Code | Entrada / salida (USD por millón de tokens) | Rol sugerido |
|---|---|---|---|
| Claude Fable 5.2 | `fable` | $8 / $40 | Excepcional: arquitectura cross-solución, migraciones |
| Claude Opus 5.5 | `opus` | $4 / $20 | **Orquestador**, diseño, problemas difíciles |
| Claude Sonnet 5.5 | `sonnet` | $2 / $10 | Implementación, tests, refactor acotado |
| Claude Haiku 5.5 | `haiku` | $0,10 / $0,50 | Exploración, búsquedas, resúmenes, tareas mecánicas |

> **Sobre "Duet":** no es un modelo de la línea Claude. Si se refería a otro producto o a un nombre interno, conviene confirmarlo. Este documento asume Opus o Fable como orquestador.

> **Dato clave:** Haiku 5.5 es **20 veces más barato que Sonnet** y 40 veces más barato que Opus. Mover a Haiku toda la lectura y exploración es la palanca de ruteo más rentable.

---

## 3. ¿Solo Anthropic o un framework externo?

### 3.1 Comparación

| Criterio | **Claude Code nativo** | Claude Agent SDK | Managed Agents (API) | LangGraph | CrewAI | AG2 (AutoGen) |
|---|---|---|---|---|---|---|
| Integración con VS Code (donde ya trabajan los devs) | ✅ Nativa | ⚠️ Hay que construirla | ❌ Remoto | ❌ Hay que construirla | ❌ | ❌ |
| Facturación | Suscripción Team/Enterprise o API | API por token | API por token y sesión | API por token | API por token | API por token |
| Ruteo de modelo por subagente | ✅ `model:` por agente, más override por invocación | ✅ | ✅ (roster multiagente) | ✅ (manual) | ✅ (manual) | ✅ (manual) |
| Herramientas de archivo, bash, git ya resueltas | ✅ | ✅ | ✅ (sandbox) | ❌ Hay que escribirlas | ❌ | ❌ |
| Prompt caching y compactación de contexto optimizados | ✅ Automático | ✅ | ✅ | ⚠️ Manual | ⚠️ | ⚠️ |
| Permisos, aprobación humana, hooks | ✅ | ✅ | ✅ | ⚠️ Manual | ⚠️ | ⚠️ |
| Mantenimiento propio | Markdown y YAML | Código Python/TS | Config | Código Python, estado, infra | Código Python | Código Python |
| Adopta nuevos modelos o features de Anthropic | ✅ Inmediato (aliases) | ✅ Al actualizar el SDK | ✅ | ⚠️ Lo que soporte el wrapper | ⚠️ | ⚠️ |
| Gobierno centralizado (modelos permitidos, permisos) | ✅ Managed settings | Manual | Consola | Manual | Manual | Manual |

### 3.2 Por qué no LangGraph, CrewAI ni AG2

1. **Costo.** Obligan a facturar por API token a token y pierden el beneficio de la suscripción de Claude Code que la empresa ya habilita.
2. **Duplicación.** Habría que reescribir lo que Claude Code ya resuelve y prueba: lectura y edición de archivos, bash, git, permisos, compactación y caching. Eso suma código en Python que alguien del equipo tiene que mantener, en un equipo que trabaja en VFP.
3. **Atraso.** Cada mejora de Anthropic (nuevo modelo, effort, workflows, caching) llega primero a Claude Code. Los frameworks la incorporan después, si la incorporan.
4. **No aportan valor específico al dominio.** El conocimiento de Organic (convenciones VFP, ADN, Generator, mocks) vive en los markdown de agentes y skills, sin importar el orquestador.

### 3.3 Cuándo sí usar algo distinto de Claude Code interactivo

| Caso | Herramienta recomendada (sigue siendo Anthropic) |
|---|---|
| Revisión automática de PRs en el pipeline (Azure DevOps o GitHub) | `claude -p` (headless) con los mismos agentes del repo |
| Tareas programadas (por ejemplo, el análisis nocturno de tests inestables del pipeline) | Claude Agent SDK o Managed Agents con deployment programado |
| Servicio interno con UI propia | Claude Agent SDK |

LangGraph solo tendría sentido si el día de mañana se necesita orquestar **varios proveedores de LLM** en un mismo grafo. Hoy no es el caso.

### 3.4 Recomendación

**Claude Code nativo como plataforma única.** Los mismos agentes y skills se reutilizan en modo headless (`claude -p`) para CI, y con el Agent SDK si alguna vez se necesita un servicio.

---

## 4. Modelo de ruteo por niveles

### 4.1 Niveles

| Nivel | Modelo (alias) | Effort | Tipo de trabajo | Ejemplos Organic |
|---|---|---|---|---|
| **T0 – Mecánico** | `haiku` | low | Buscar, listar, inventariar, resumir logs, aplicar un cambio ya especificado línea por línea | "¿Dónde se usa `ObtenerIdPuesto`?", inventario de catch vacíos, resumen de un log de pipeline, renombrar según una lista |
| **T1 – Estándar** | `sonnet` | medium | Implementación acotada con patrón conocido, tests unitarios, refactor local, code review de un diff | Agregar un método a una entidad Feline, crear un test FoxUnit, migrar un test Legacy a FoxUnit |
| **T2 – Complejo** | `opus` | high | Diseño, bugs no triviales, refactor transversal, cambios en Core o Generator, análisis de causa raíz | Rediseño de `goServicios`, salida no determinista del Generator, tests inestables en paralelo |
| **T3 – Excepcional** | `fable` (si está habilitado) | high | Arquitectura cross-solución, migraciones grandes, decisiones caras de revertir | Plan de migración Dragon 2028, prerrequisitos .NET, cambios de jerarquía Core → Feline |

El **orquestador** (sesión principal) corre en `opus` con effort medium. Clasifica, delega, integra y revisa los resultados. Como regla general, **no lee archivos de más de unas 300 líneas**: eso se delega a T0.

### 4.2 Rúbrica de clasificación

El orquestador suma puntos antes de delegar:

| Señal | +0 | +1 | +2 |
|---|---|---|---|
| Archivos afectados | 1–2 | 3–10 | >10 |
| Soluciones Organic tocadas | 1 | 2 | 3 o más |
| Capa | Negocio (Feline/DF/ZL) | Drawing | Core o Generator |
| Ambigüedad del pedido | Especificado | Hay que decidir detalles | Hay que diseñar |
| Reversibilidad o riesgo | Trivial, con tests | Sin tests | Afecta datos, ADN o API pública |

**0–1 → T0 · 2–4 → T1 · 5–7 → T2 · 8 o más → T3**

### 4.3 Reglas de escalamiento y desescalamiento

- **Escalar:** si un subagente falla 2 veces en la misma tarea (no compila, test rojo, reporta bloqueo), se reintenta en el nivel siguiente con el diagnóstico del intento fallido.
- **Desescalar:** si un T2 produce un plan detallado, la ejecución de cada paso del plan se delega a T1, o a T0 si es mecánica.
- **No delegar** lo que el orquestador resuelve en menos de 5 acciones: delegar también tiene costo (prompt del subagente y resumen de vuelta).
- **Paralelizar** solo trabajo independiente, por ejemplo una exploración por solución.

---

## 5. ¿Archivo de configuración o autodetección de modelos?

### 5.1 Opciones evaluadas

| Opción | Ventaja | Problema |
|---|---|---|
| **A. Config con IDs fijos** (`claude-sonnet-5-5`) | Predecible | Queda vieja con cada lanzamiento; hay que editarla a mano |
| **B. El LLM evalúa en el momento qué modelos hay y cuál conviene** | "Se adapta solo" | No es determinista, gasta tokens en cada tarea y el modelo **no sabe con certeza** qué tiene habilitado la empresa. Dos devs obtienen resultados distintos |
| **C. Híbrida: niveles por capacidad + aliases + política empresa + chequeo determinístico** | Se actualiza sola con cada modelo nuevo, la empresa la gobierna y es reproducible | Requiere una skill de chequeo (simple) |

### 5.2 Recomendación: opción C

1. **El config declara niveles, no modelos.** Cada nivel apunta a un **alias** (`haiku`, `sonnet`, `opus`, `fable`). Claude Code resuelve el alias al último modelo de esa familia, así que cuando sale Sonnet 6 se usa automáticamente.
2. **La empresa define qué está habilitado** mediante *managed settings* de Claude Code (lista de modelos permitidos, modelo por defecto y las variables `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL` y `ANTHROPIC_DEFAULT_HAIKU_MODEL`, que permiten fijar a qué versión apunta cada alias si se quiere congelar). Esa configuración es la que manda y no hace falta que el agente la "descubra".
3. **Cadena de fallback declarada:** `fable → opus → sonnet → haiku`. Si `fable` no está habilitado, T3 corre en `opus` con effort `max`.
4. **Skill `/modelos-check` determinística.** Lee los settings efectivos (y, si hay API key, consulta `GET /v1/models`), informa qué alias están disponibles y genera `model-routing.resolved.yaml`. Se corre al instalar el plugin y cuando la empresa cambia la política, no en cada tarea.

### 5.3 Ejemplo de `model-routing.yaml`

```yaml
# Fuente única de verdad del ruteo. NO usar IDs de modelo, solo aliases.
version: 1
fallback_chain: [fable, opus, sonnet, haiku]

tiers:
  T0: { model: haiku,  effort: low    }
  T1: { model: sonnet, effort: medium }
  T2: { model: opus,   effort: high   }
  T3: { model: fable,  effort: high, fallback: { model: opus, effort: max } }

orchestrator: { model: opus, effort: medium }

roles:                 # nivel por defecto de cada agente (el orquestador puede escalarlo)
  explorador:     T0
  auditor:        T1   # T0 para chequeos tipo lint (catch vacíos, rutas duras)
  developer:      T1
  test-engineer:  T1
  refactor:       T1   # T2 si es transversal o toca Core/Generator
  arquitecto:     T2   # T3 para cross-solución
```

Un script (el mismo generador de agentes filtrados por solución que ya proponía el informe de unificación) **vuelca `model` y `effort` al frontmatter** de cada agente. Así el YAML es la única fuente y los `.md` son derivados.

---

## 6. Ahorro de tokens más allá del ruteo

Ordenadas por impacto estimado:

| # | Medida | Impacto estimado |
|---|---|---|
| 1 | **Agentes filtrados por solución.** Generar `developer.md` y los demás solo con lo genérico más los bloques de la solución activa. `test-engineer` pasaría de ~30 k a ~6–9 k tokens | −60 a −80 % del costo fijo por invocación |
| 2 | **Conocimiento de referencia en skills o archivos bajo demanda.** Tablas de mocks, taxonomías y deuda por solución no van en el system prompt: el agente las lee solo cuando las necesita | −20 a −40 % adicional |
| 3 | **Exploración con Haiku que devuelve conclusiones, no volcados de archivos.** El orquestador nunca recibe archivos enteros | 20 veces más barato que leer con Sonnet y 40 veces más que con Opus |
| 4 | **`effort` por rol** (low en T0, medium en T1) | Menos razonamiento y llamadas más consolidadas |
| 5 | **No delegar tareas chicas** (<5 acciones) y no lanzar agentes paralelos innecesarios | Evita pagar el prompt del subagente |
| 6 | **CLAUDE.md estable**, sin fechas ni datos volátiles arriba | Maximiza los aciertos de prompt cache |
| 7 | **Workflows multiagente solo con pedido explícito** del dev | Evita ráfagas de decenas de agentes |

**Medición:** `/cost` y `/usage` por sesión, telemetría OpenTelemetry de Claude Code (tokens por modelo y por agente) y el panel de analytics de Claude Enterprise para la vista por equipo. Sin baseline no se puede demostrar el ahorro (§9).

---

## 7. Arquitectura propuesta

```mermaid
flowchart TD
    DEV[Desarrollador en VS Code] --> ORQ

    subgraph CC[Claude Code]
        ORQ["Orquestador (sesión principal)<br/>opus · effort medium<br/>skill /orquestar: rúbrica T0–T3"]
        ORQ -->|T0| EXP["explorador<br/>haiku · solo lectura"]
        ORQ -->|T1| DEVA["developer<br/>sonnet"]
        ORQ -->|T1| TST["test-engineer<br/>sonnet"]
        ORQ -->|T1/T2| REF["refactor<br/>sonnet → opus"]
        ORQ -->|T0/T1| AUD["auditor<br/>haiku / sonnet · solo lectura"]
        ORQ -->|T2/T3| ARQ["arquitecto<br/>opus → fable · solo lectura, produce planes"]
    end

    CFG[(model-routing.yaml)] -.genera frontmatter.-> CC
    POL[(Managed settings empresa<br/>modelos permitidos · permisos)] -.restringe.-> CC
    CHK["/modelos-check"] -.resuelve fallbacks.-> CFG
    SK[(Skills por solución<br/>Core · Drawing · Feline · DF · ZL · Generator)] -.carga bajo demanda.-> DEVA & TST & REF & AUD
```

### Roster

| Agente | Nuevo o existente | Modelo por defecto | Herramientas | Responsabilidad |
|---|---|---|---|---|
| Orquestador | Sesión principal + skill `/orquestar` | `opus` | Todas | Clasificar, delegar, integrar, verificar, hablar con el dev |
| `explorador` | **Nuevo** | `haiku` | Read, Glob, Grep | Ubicar código, inventarios, resúmenes. Devuelve conclusiones con `archivo:línea` |
| `arquitecto` | **Nuevo** | `opus` (T3: `fable`) | Read, Glob, Grep | Diseño y planes paso a paso ejecutables por T1. No edita |
| `developer` | Existente (achicado) | `sonnet` | Read, Edit, Write, Bash… | Implementación |
| `test-engineer` | Existente (achicado) | `sonnet` | Ídem | Tests |
| `refactor` | Existente (achicado) | `sonnet` | Ídem | Refactor sin cambio de comportamiento |
| `auditor` | Existente (achicado) | `sonnet` | Solo lectura | Revisión; el orquestador lo baja a `haiku` para chequeos mecánicos |

**Mecanismo clave:** cada agente tiene un `model:` por defecto en su frontmatter, y el orquestador puede **pasarle otro modelo en cada invocación** (parámetro `model` de la herramienta Agent). Con eso se escala o desescala sin duplicar agentes.

---

## 8. Gobernanza y distribución

- **Plugin interno `zoologic-agentes`**, publicado en un marketplace privado (repo git interno). Contiene agentes, skills (`/orquestar`, `/modelos-check`, skills por solución), hooks y `model-routing.yaml`. Cada dev lo instala una vez y las actualizaciones llegan con el plugin, en lugar de copiar `.md` entre las 6 soluciones.
- **Managed settings de la empresa**, administradas por IT o el líder técnico: modelos permitidos, modelo por defecto, permisos (por ejemplo, prohibir `git push` sin aprobación) y telemetría habilitada.
- **Hooks útiles:** bloquear la edición de archivos `Din_*` generados; recordar el encoding Windows-1252 al escribir `.prg`; registrar qué agente y qué modelo resolvió cada tarea, para las métricas.

---

## 9. Plan por fases y métricas

| Fase | Duración | Contenido | Criterio de salida |
|---|---|---|---|
| **0. Baseline** | 1 semana | Medir tokens y costo por tarea con los agentes actuales en 10 tareas reales tipificadas | Tabla de costo por tipo de tarea |
| **1. Achicar agentes** | 1–2 semanas | Generador de agentes filtrados por solución y conocimiento de referencia en skills | −50 % de tokens fijos sin pérdida de calidad en las 10 tareas |
| **2. Ruteo** | 1–2 semanas | `model-routing.yaml`, `explorador`, `arquitecto`, `/orquestar`, `/modelos-check` | ≥60 % de las delegaciones en T0/T1 |
| **3. Piloto** | 3–4 semanas | 2–3 devs (al menos uno de Core o Generator y uno de negocio) | KPIs abajo |
| **4. Despliegue** | — | Plugin en el marketplace interno, managed settings y CI con `claude -p` | — |

**KPIs:**

- Tokens y USD **por tarea completada**, no por request.
- Distribución de delegaciones por nivel (T0/T1/T2/T3).
- Tasa de escalamiento (si es alta, la rúbrica subestima la complejidad).
- Retrabajo: cambios rechazados en code review humano.
- Satisfacción del dev (≥4/5).

---

## 10. Riesgos y puntos a verificar

| Riesgo o punto | Mitigación |
|---|---|
| Los nombres exactos de los campos de settings y frontmatter (`effort`, lista de modelos permitidos, variables de alias) pueden cambiar entre versiones de Claude Code | El prompt de construcción (§11) exige verificarlos contra la documentación vigente antes de escribir |
| Fable puede no estar habilitado en el plan de la empresa | Fallback declarado: T3 corre en `opus` con effort `max` |
| Haiku puede quedarse corto en código VFP con convenciones propias | Usarlo solo para lectura y tareas mecánicas, nunca para escribir lógica de negocio |
| Ruteo mal calibrado (todo termina en T2) | KPI de distribución por nivel y ajuste de la rúbrica tras el piloto |
| El orquestador en Opus gasta mucho si lee código | Regla explícita en `/orquestar`: no leer archivos grandes, siempre delegar a `explorador` |
| Si una parte del equipo usa API key en lugar de suscripción, el costo es por token | Analytics por usuario y límites de gasto desde la consola o Enterprise |

---

## 11. Prompt para construirlo

> Copiar y pegar en una sesión nueva de Claude Code abierta en `c:\LinceV3`. Es autocontenido.

```text
Objetivo: construir un sistema agéntico orquestado para el desarrollo de la familia Organic
(Visual FoxPro 9; soluciones Core, Drawing, Feline, Dragonfish, ZL, Generator) usando SOLO
Claude Code nativo (sin LangGraph/CrewAI/AG2). Un orquestador (sesión principal, Opus) clasifica
cada tarea por complejidad y la delega al modelo más barato capaz, para minimizar tokens.

Contexto existente:
- Agentes actuales en c:\LinceV3\.claude\agents\: auditor.md, developer.md, refactor.md,
  test-engineer.md. Todos con `model: sonnet` fijo y de 40 a 110 KB (10k–30k tokens de system
  prompt). Usan etiquetas por solución: **[Core]**, **[Dragonfish]**, [Negocio: Feline · Dragonfish · ZL],
  [Framework: Core · Drawing], etc. Leer c:\LinceV3\Juan\Agentes Ia\Unificado\README-agentes.md
  para entender la convención de etiquetas.
- Análisis y diseño: c:\LinceV3\Juan\Agentes Ia\propuesta-sistema-agentico-orquestado.md
  (leer secciones 4 a 8 antes de empezar).

Paso 0 — Verificación (obligatorio, antes de escribir nada):
Consultá la documentación vigente de Claude Code (usá el agente claude-code-guide) y confirmá
los nombres exactos de: (a) campos del frontmatter de subagentes (model, effort, tools,
aliases válidos de modelo, incluido `fable`); (b) cómo el orquestador pasa un modelo distinto
por invocación; (c) managed settings para restringir modelos permitidos y fijar el modelo por
defecto; (d) variables de entorno que fijan a qué versión apunta cada alias; (e) estructura de
un plugin y de un marketplace privado. Mostrame un resumen de lo verificado y cualquier
diferencia con lo que asume la propuesta antes de seguir.

Paso 1 — Configuración de ruteo:
Crear c:\LinceV3\.claude\model-routing.yaml con los niveles T0 (haiku, low), T1 (sonnet, medium),
T2 (opus, high), T3 (fable, high; fallback opus/max), orquestador (opus, medium),
fallback_chain [fable, opus, sonnet, haiku] y el nivel por defecto de cada rol
(explorador T0, auditor T1, developer T1, test-engineer T1, refactor T1, arquitecto T2).
Solo aliases, nunca IDs de modelo.

Paso 2 — Generador de agentes:
Escribir un script (PowerShell, sin dependencias externas) que:
  a) tome los 4 agentes maestros y, para cada solución, genere una versión filtrada que contenga
     solo lo genérico + los bloques cuya etiqueta incluya esa solución;
  b) aplique `model` y `effort` desde model-routing.yaml al frontmatter;
  c) mueva tablas de referencia largas (mocks, taxonomías, deuda por solución) a archivos de
     skill por solución que el agente lee bajo demanda, dejando en el agente una línea
     "si necesitás X, leé <ruta>";
  d) informe tamaño antes/después y tokens estimados de cada archivo.
No modificar los maestros; la salida va a una carpeta nueva. Mantener encoding y estilo del original.

Paso 3 — Agentes nuevos:
  - explorador: haiku, effort low, tools Read/Glob/Grep. Devuelve conclusiones con
    archivo:línea, nunca volcados de archivos completos. Máximo ~40 líneas de respuesta.
  - arquitecto: opus, effort high, solo lectura. Produce planes paso a paso, cada paso
    ejecutable por un agente T1 sin más contexto, con archivos a tocar y criterio de verificación.

Paso 4 — Skill /orquestar (instrucciones para la sesión principal):
  - Rúbrica de puntaje (archivos afectados, soluciones tocadas, capa, ambigüedad,
    reversibilidad) → T0 (0–1), T1 (2–4), T2 (5–7), T3 (8+).
  - Reglas: no leer archivos de más de 300 líneas, delegarlos a explorador; no delegar tareas
    de menos de 5 acciones; escalar un nivel tras 2 fallos con el diagnóstico; desescalar la
    ejecución de planes de T2 a T1/T0; paralelizar solo trabajo independiente; workflows
    multiagente solo si el dev lo pide.
  - Al delegar, indicar el nivel elegido y el motivo en una línea (sirve para las métricas).

Paso 5 — Skill /modelos-check:
Determinística (sin pedirle al modelo que "adivine"). Lee los settings efectivos (usuario,
proyecto, managed) y, si hay ANTHROPIC_API_KEY, consulta GET /v1/models. Reporta qué aliases
están habilitados, aplica la fallback_chain y escribe model-routing.resolved.yaml.

Paso 6 — Empaquetado:
Armar un plugin `zoologic-agentes` (agentes generados, skills, model-routing.yaml, script
generador) listo para un marketplace privado en git. Incluir hooks para: bloquear edición de
archivos Din_* generados y registrar agente+modelo+nivel de cada delegación en un log local.
Incluir un ejemplo de managed-settings.json (modelos permitidos, permisos) para que IT lo aplique.

Paso 7 — Validación:
Proponé 3 tareas reales de distinta complejidad (una T0, una T1 y una T2) en Organic.Feline
o Organic.Core. Para cada una, estimá tokens con los agentes actuales vs el sistema nuevo.
No ejecutes las tareas sin mi confirmación. Entregá un resumen con: archivos creados, tamaños
antes/después, diferencias encontradas en el Paso 0 y pendientes.

Restricciones: no tocar código productivo VFP; no hacer commits ni push; preguntar antes de
sobrescribir cualquier archivo existente en .claude\.
```
