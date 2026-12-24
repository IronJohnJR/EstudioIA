# Plan de mejora de los roles de agentes: Organic.Feline y Organic.Dragonfish

> Fecha: 2026-12-05 · Alcance: `.claude/agents/*.md`, `.github/agents/*.agent.md`, `CLAUDE.md`, `AGENTS.md`, `.github/instructions`, `.claude/commands` y pipelines de Organic.Feline y Organic.Dragonfish.
> Disparadores: el PR 15744 de Feline (tests `z_TestU_*`) y la rama `merge_bug16136_master` de Feline, una rama de prueba que se usa **solo como referencia** para extraer la convención de nombres de métodos agregada a los markdown (su código no se toma).

---

## 1. Resumen ejecutivo

- **Los tests `z_TestU_*` los escribió un agente, y el segundo es una copia del primero.** `z_TestU_ModeloMoneda` tiene un encabezado típico de agente ("ver el reporte de entrega"). `z_TestU_ComponenteStockPrecargaCombinaciones` se commiteó con `Co-Authored-By: Claude` y calca la estructura del primero, prefijo incluido. El agente tomó **el archivo vecino como plantilla, por encima de la regla escrita**.
- **Las instrucciones de los agentes nunca pidieron `z_` ni `TestU_`.** Ya decían `Tests_` + `FxuTestCaseDovfp`. El problema es que **las reglas son solo positivas**: ningún documento dice qué está prohibido.
- **La documentación se contradice.** Sobre todo en Dragonfish, los archivos más cercanos al código (`Organic.Tests.Autobuild/CLAUDE.md`, `testing.instructions.md`, `test-generation.md`, `.github/agents/test-engineer.agent.md`) piden `Test_` en singular con `FxuTestCase`/`TestCase`. Unas 40 menciones apuntan a una carpeta `Organic.Tests/` que ya no existe.
- **Los agentes siguen con el modelo de un solo proyecto de tests**, donde la carpeta separaba legacy de dovfp. No reflejan el modelo actual, con varios proyectos: `Organic.Tests.Autobuild` carga el entorno y contiene legacy más dovfp con entorno; `Organic.Tests.Unit` no carga el entorno y contiene solo dovfp. Tampoco dan un criterio para elegir el proyecto, y los `z_TestU_*` nacieron justo en esa zona gris (sección 2.4).
- **El arreglo del PR 15744 quedó a medias.** Los archivos pasaron a llamarse `TestU_*`, que tampoco es la convención: deberían ser `Tests_*`. En Dragonfish, `Organic.Tests.Unit/tests/Test_Colorytalle_FactoryServicioProducto.prg` tampoco la cumple, porque usa `Test_` en singular para la clase.
- **No hay ninguna validación automática**: ni hooks de Claude Code, ni pre-commit, ni pipeline de PR. El pipeline corre solo en `master`. Un nombre mal puesto, lo haya escrito una persona o una IA, llega a master si quien revisa no lo ve.
- **Las copias de los agentes están desfasadas entre repos.** La convención de nombres de métodos de la rama 16136 está solo en los `.claude/agents` de Feline. Faltan los espejos de Copilot y las demás soluciones.

---

## 2. Análisis del caso: ¿agente o desarrollador?

### 2.1 Origen de cada test

| Clase (nombre original) | Commit que la creó | Autor / fecha | Señal de IA | Herencia | Estado en master |
|---|---|---|---|---|---|
| `z_TestU_ModeloMoneda` | `2fa226bd` "Habilitar segundo proyecto de tests unitarios dovfp" (726 archivos). Llega a master con el PR 15194 | jrossano · 2026-10-27 | **Sin trailer**, pero el encabezado es de agente: `* ...ver el reporte de entrega para el detalle y la justificacion.`, separadores `*=====` por método, español sin acentos con `Chr(243)` | `FxuTestCaseDovfp` | Renombrado a `TestU_ModeloMoneda.prg` |
| `z_TestU_ComponenteStockPrecargaCombinaciones` | `f5d9d903` "Bug 16090: Incremento en los tiempos de Movimiento de stock..." | mnavas · 2026-11-26 | **`Co-Authored-By: Claude Opus 5.5`**. Copia la estructura del anterior: prefijo, `oHelper`/`oDatosOriginal`, Setup/TearDown que guarda y restaura `goServicios.Datos`, clase `Helper...` al pie | `FxuTestCaseDovfp` | Renombrado a `TestU_ComponenteStockPrecargaCombinaciones.prg` en el squash del PR 15744 (`ace5d4d6`) |
| `Tests_ComponenteImpuestosRedondeosEnIva` | `6577f888` "Refactoring por plan de IA" | jrossano · 2026-11-11 | El mensaje lo dice. El encabezado trae "REGLAS DEL PATRON (plantilla...)" | `FxuTestCaseDovfp` | ✅ |
| `Tests_CotizacionComprobanteDeCompras` | `a603cf5e` "Corrección de tests para utilizar la nueva forma de mockear" | ebatalla · 2026-11-30 | Sin trailer. El estilo del encabezado (`Proposito/Origen`, `Que se mockea y que no:`) sugiere agente | `FxuTestCaseDovfp` | ✅ |

**Conclusión:** los cuatro tests se hicieron con asistencia de IA. Dos salieron bien y dos mal. La diferencia no estuvo en quién escribió (persona o IA), sino en **qué tomó el agente como referencia**:
- En los dos correctos, el agente partió de la regla o de un plan explícito.
- El primer `z_` se generó dentro de un commit masivo, con contexto de migración, y nadie lo revisó.
- El segundo copió al primero, porque era el único ejemplo de "test unitario dovfp en Autobuild" que tenía cerca.

### 2.2 Qué decían los documentos en cada fecha

| Fecha | Qué decían los agentes (`.claude/agents`) | ¿Mencionaban `z_` / `TestU_`? |
|---|---|---|
| 2026-10-27 (`2fa226bd`) | `refactor.md:309` "`Tests_[Modulo]` (prefijo **plural**)" · `test-engineer.md:97` "prefijo `Tests_` en clase/archivo" · `auditor.md:199` "clase con prefijo `Tests_`" | No |
| 2026-11-26 (`f5d9d903`) | `test-engineer.md:151` "clase `Tests_<Modulo>` que hereda `AS FxuTestCaseDovfp`" · `auditor.md:334-335` igual · `zTestU_` aparece solo como prefijo de **métodos** de Dragonfish "que se quitan al migrar" | No |
| 2026-11-30 (PR 15792) | Se agrega la regla 2.0 legacy `zTest<Tipo>_<Nombre>` (`zTestU_`, `zTestI_`) | No |

El nombre `z_TestU_` mezcla dos convenciones: el prefijo legacy de **métodos** `zTestU_` (2.900 usos en Feline) con una clase FoxUnit (`FxuTestCaseDovfp`). Como ninguna regla decía "un nombre `zTest*` implica legacy y `FxuTestCase`; un nombre FoxUnit nunca lleva `z`", la mezcla no chocaba con nada.

### 2.3 Por qué el review no lo detectó

- El primer archivo entró dentro de un commit de 726 archivos (la creación de `Organic.Tests.Unit` y el renombrado `Organic.Tests` → `Organic.Tests.Autobuild`). En un diff de ese tamaño, nadie revisa los nombres archivo por archivo.
- El segundo entró en un PR de bug de performance. Quien revisa se concentra en `componentestock.prg`, y el nombre del test es un detalle.
- Los dos son tests verdes: compilan y pasan, y `dovfp test` los descubre por herencia, no por nombre. **Nada falla**, así que nada avisa.
- El squash elimina el trailer `Co-Authored-By`, y en master ya no queda rastro de que hubo IA.

---

### 2.4 Contexto: cambió el modelo de proyectos de test y los agentes siguen con el anterior

**Modelo original:** había **un solo proyecto de tests** (`Organic.Tests/`) y la **carpeta** separaba los dos mundos: `Tests.Legacy/` para legacy y `Tests/` para dovfp/FoxUnit.

**Modelo actual:** se admiten **varios proyectos de tests**, cada uno con su `.vfpproj` y su runner, y la primera convención es esta:

| Proyecto | Carga el entorno (`_Screen.zoo`, `goServicios`, base de datos, mocks globales de `mainTest.prg`) | Contiene | Runner |
|---|---|---|---|
| **`Organic.Tests.Autobuild`** | **Sí**, todo el entorno | Tests **legacy** (`Tests.Legacy/`) **y** tests **dovfp que necesitan el entorno** (`Tests/`, `Tests/Migrados/`) | `mainTest.prg` |
| **`Organic.Tests.Unit`** | **No** | **Solo tests dovfp** (`Tests/`), con dependencias inyectadas o mockeadas. **Ningún legacy** | `mainTestU.prg` |

Entonces, el **proyecto** responde "¿necesita el entorno?" y, dentro de `Organic.Tests.Autobuild`, la **carpeta** responde "¿legacy o dovfp?".

**Qué siguen diciendo los agentes** (`.claude/agents/test-engineer.md`, igual en Feline y Dragonfish), en la "Tabla de testing" (líneas ~51-67 en Feline):
- "Comunes: raíz `Organic.Tests/`; legacy en `Tests.Legacy/`; ... `Organic.Tests/.legacy-tests-build/`; runner `mainTest.prg`". Es el modelo de un solo proyecto.
- La fila "Carpeta FoxUnit" asume que el dovfp va en `Organic.Tests/Tests/`. La nota ¹ dice que en Dragonfish "**todavía no existe**", y eso ya no es cierto: existe `Organic.Tests.Unit/tests/`.
- El runner aparece como `dovfp test Organic.Tests/Organic.Tests.vfpproj`, y `SetupRegistry`, `ServicioDatosProxy` y los fixtures, bajo `Organic.Tests/`.
- **No hay ningún criterio para elegir el proyecto.** Un agente que crea un test dovfp no tiene una regla que le diga "si usa `_Screen.zoo` / `goServicios` / datos reales → `Autobuild/Tests`; si no → `Unit/Tests`".

Esta es justamente la zona gris donde nacieron los `z_TestU_*`: tests dovfp ("U" de unitario) que necesitaban el entorno, guardaban y restauraban `goServicios.Datos`, y por eso terminaron en `Organic.Tests.Autobuild/Tests/`. El agente no tenía un modelo de proyectos claro e improvisó un nombre que decía "unitario, pero acá".

---

## 3. Causas raíz

| # | Causa | Evidencia | Se ataca en |
|---|---|---|---|
| C1 | **Reglas solo positivas**: dicen qué usar, nunca qué está prohibido | La palabra `TestU_` no aparece en ningún `.md`, `.yml` ni `.ps1`. Nada prohíbe `z_`, `Test_` en clase ni typos como `zTets` (Feline tiene `zTetsComponenteFiscalEnComprobantesDeVentas.prg`) | Fase 2 |
| C2 | **Docs contradictorios, y los más cercanos al código son los peores** | Dragonfish `Organic.Tests.Autobuild/CLAUDE.md:16`: "FoxUnit → clase `Test_*` ... hereda `AS FxuTestCase` **sin** `Of`", contra `test-engineer.md:151`: `Tests_` + `FxuTestCaseDovfp`. Ver lista completa en el Anexo B | Fase 1 |
| C3 | **Los agentes describen el modelo de un solo proyecto** (ver 2.4) | Unas 40 menciones a `Organic.Tests/` en los agentes de las dos soluciones. No hay ningún criterio para elegir entre `Organic.Tests.Autobuild` (con entorno) y `Organic.Tests.Unit` (sin entorno, solo dovfp), y los `z_` cayeron justo en esa zona gris | Fase 1 (1.3) |
| C4 | **El archivo vecino le gana a la regla** | El segundo `z_` es un calco del primero. Los agentes priorizan "imitar el patrón del repo", y si el patrón está mal, lo propagan | Fase 2 |
| C5 | **Sin validación determinista** | No hay hooks (`.claude/settings.json` solo tiene permisos). El pipeline dispara solo en `master` y ningún script valida nombres | Fase 4 |
| C6 | **Review humano sin checklist** | No hay plantilla de PR con ítems de convención. Los PRs grandes o de otro tema esconden los archivos de test | Fases 5 y 6 |
| C7 | **Copias de agentes desfasadas entre repos** | `.claude/agents` de Feline (2026-11-30) más nuevo que el de Dragonfish (2026-11-06). Espejos `.github/agents` muy distintos (`test-engineer.agent.md`: 526 líneas en Dragonfish contra 1.630 en Feline). La convención de métodos está solo en una rama de Feline | Fase 3 |
| C8 | **Trazabilidad de IA perdida** | El squash borra el `Co-Authored-By`, y no se puede medir qué parte del código con errores vino de IA | Fase 6 |

---

## 4. Convención canónica propuesta (texto listo para pegar)

> La idea es que este bloque viva **en un solo lugar** (`test-engineer.md`) y que los demás documentos remitan a él.

### 4.1 Tests: nombres, herencia y ubicación

**Primero se elige el proyecto, después la carpeta:**

1. **¿El test necesita el entorno?** Es decir, usa `_Screen.zoo`, `goServicios.*`, `goParametros`, `goRegistry`, base de datos, entidades reales o mocks globales de `mainTest.prg`.
   - **Sí** → `Organic.Tests.Autobuild`.
   - **No** (la clase bajo prueba se instancia aislada y sus dependencias se inyectan o mockean con `goDoVfpMock`) → `Organic.Tests.Unit`. **Preferir este siempre que sea posible.**
2. **Dentro de `Organic.Tests.Autobuild`:** legacy → `Tests.Legacy/`; dovfp → `Tests/` (o `Tests/Migrados/` si viene de un legacy).
3. **`Organic.Tests.Unit` nunca tiene legacy:** ni `zTest*`, ni `FxuTestCase`, ni `Tests.Legacy/`.
4. **El proyecto no se codifica en el nombre de la clase.** "Unitario" o "con entorno" lo indica el proyecto, no un prefijo `U`. Por eso no existe `TestU_`.

| Tipo | Proyecto / carpeta | Clase y archivo | Métodos | En el fuente se declara | Clase efectiva al ejecutar |
|---|---|---|---|---|---|
| **Legacy** | `Organic.Tests.Autobuild/Tests.Legacy/<subcarpeta>/[Test/]` | `zTest<Tipo>_<Nombre>` en las nuevas (`zTestU_`, `zTestI_`, `zTestNocturnos_`, o `zTest_<Nombre>`). Las existentes `zTest<Nombre>` no se renombran solo por esto | `zTest*` (`zTestU_*`, `zTestI_*`) | `AS FxuTestCase OF FxuTestCase.prg` (o `FxuTestListadosOrganic` en listados) | **`FxuTestCaseLegacy`**, porque `transform-legacy-tests.ps1` lo reescribe en el build. **Nunca** se escribe a mano |
| **dovfp aislado** (sin runtime Zoo ni base) | `Organic.Tests.Unit/Tests/` | **`Tests_<Modulo>`**, en plural porque agrupa varios tests | **`Test_<Descripcion>`**, en singular porque es un test específico. Formatos: `Test_<Metodo>_Debe<X>_Cuando<Y>` o `Test_Dado<X>_Cuando<Y>_Entonces<Z>` | `AS FxuTestCaseDovfp OF FxuTestCaseDovfp.prg` | `FxuTestCaseDovfp` |
| **dovfp con la app viva** | `Organic.Tests.Autobuild/Tests/` (`Migrados/` para migraciones) | **`Tests_<Modulo>`** | **`Test_*`** | `AS FxuTestCaseDovfp OF FxuTestCaseDovfp.prg` | `FxuTestCaseDovfp` |

Reglas complementarias:

- El nombre del archivo `.prg` es igual al nombre de la clase.
- Los métodos de test se declaran con `function` / `endfunc`. **Nunca** `procedure`.
- Los métodos auxiliares (helpers) **no** empiezan con `Test` ni con `zTest`. Usar `Preparar*`, `Crear*Mock`, `Verificar*`, etc. Si un helper empieza con `Test`, el runner lo puede descubrir como test.
- Los prefijos `U_` / `I_` de legacy **se quitan** al migrar a dovfp: `zTestU_Calcular` → `Test_Calcular`, **no** `Test_U_Calcular`.

### 4.2 Nombres prohibidos (lista explícita)

| ❌ Prohibido | Por qué | ✅ Correcto |
|---|---|---|
| `z_<Cualquier cosa>` | Mezcla el prefijo legacy con un nombre FoxUnit | `Tests_<Modulo>` o `zTest<Tipo>_<Nombre>` |
| `TestU_`, `TestI_`, `Tests_U_` | `U_`/`I_` es una marca legacy de métodos y no existe en dovfp | `Tests_<Modulo>` |
| `Test_<Modulo>` como **clase** | Una clase agrupa varios tests: va en plural | `Tests_<Modulo>` |
| `Tests_<X>` como **método** | Un método es un único test: va en singular | `Test_<X>` |
| `TestX` / `TestsX` sin guion bajo | Rompe el patrón de prefijo | `Tests_X` |
| `zTest*` heredando de `FxuTestCaseDovfp` | Un nombre legacy implica herencia legacy | Elegir uno de los dos mundos |
| `Tests_*` heredando de `FxuTestCase` o `TestCase` | Un nombre dovfp implica `FxuTestCaseDovfp` | `AS FxuTestCaseDovfp OF FxuTestCaseDovfp.prg` |
| Declarar `FxuTestCaseLegacy` en un fuente | La genera el transform del build | `AS FxuTestCase OF FxuTestCase.prg` |
| Typos de prefijo (`zTets`, `Tets_`) | No pasan la regex | — |

### 4.3 Nombres de métodos (convención extraída de los markdown de la rama de referencia `merge_bug16136_master`)

Tomada textualmente de `developer.md` §1.3 en la rama de referencia (commit `051e5dbc`; solo el texto, no el código). Se propone llevarla a todos los repos en el PR de la etapa B. **El ejemplo `InstanciarEntidadAsiento()` no existe en la rama real del bug: ver 2.5.**

> **Nombre del método: lo que hace, no quién lo usa.** El nombre de un método (también un seam o un método extraído) describe **lo que hace y lo que devuelve**, no el caso de uso de quien lo llama hoy ni el test que lo necesita.

| Verbo | Significado | Ejemplo |
|---|---|---|
| `Obtener<X>()` | Devuelve **siempre la misma instancia**, guardada en la clase. Quien la pide **no** la libera. También sirve para leer `goParametros` de forma encapsulada | `ObtenerColaborador()` |
| `Instanciar<X>()` / `InstanciarEntidad<Entidad>()` | Devuelve una **instancia nueva en cada llamada**, y quien la pide es su dueño y la libera | `Ent_Asiento.InstanciarEntidadAsiento()` |
| `Inyectar<X>()` | Reemplaza la dependencia desde afuera | `InyectarColaborador( toColaborador )` |
| `Liberar<X>()` | Libera la dependencia propia | `LiberarColaborador()` |
| `Crear` / `Generar` / `Grabar` | Solo si el método **realmente** crea, genera o persiste un dato de negocio | `GenerarAsientoDeAjustePorInflacion()` |

Caso real: el agente propuso `CrearAsientoReverso()` para un método que solo hace `return _Screen.zoo.InstanciarEntidad( "ASIENTO" )`. Ese nombre promete crear algo que el método no crea y lo ata a su único llamador. El nombre correcto es `InstanciarEntidadAsiento()`.

Propuesta de agregado (hoy falta en la rama): **un método que devuelve un objeto se nombra por el objeto que devuelve y por cómo lo devuelve (guardado o nuevo), no por la operación que hará con él quien lo llama.** Si al nombrarlo aparece el contexto del llamador (`...Reverso`, `...ParaCierre`, `...DelTest`), casi siempre sobra.

---

## 5. Plan por fases

> Responsable sugerido: **R** = referente de agentes (Juan), **Dev** = cualquier desarrollador, **Infra** = quien administra pipelines y branch policies.

### 5.0 Fases y PRs

| Etapa | Contenido | PRs | Qué toca |
|---|---|---|---|
| **A: Correcciones de código** (Fase 0) | Renombres de tests fuera de convención | 1 PR en Feline y 1 en Dragonfish (o dentro de un PR de bug del mismo módulo) | Solo `.prg` de tests (en Windows-1252) |
| **B: Contenido de los agentes** (Fases 1 + 2) | Fuente única, modelo de proyectos, nombres prohibidos, convención de métodos (extraída de la rama de referencia), guardián sin bloquear | **1 PR en Feline + 1 PR en Dragonfish** | Solo documentación: `.claude/agents`, `.claude/commands`, `CLAUDE.md`, `AGENTS.md`, `.github/instructions`, `.github/agents` (estos últimos solo se corrigen donde contradicen, porque se deprecan en C) |
| **C: Maestro en Core + sincronización + deprecación de Copilot** (Fase 3) | El maestro pasa a `Organic.Core`, se agrega `Sync-Agents.ps1` y se eliminan los espejos de Copilot | 1 PR en Core (maestro + script + pipeline de sync) y 1 PR por repo destino, generado por el script | Solo agentes y el script. **No toca código ni el pipeline de build** |
| **D: Validación determinista** (Fase 4) | `Test-NamingConventions.ps1`, hooks, paso de PR en modo advertencia | 1 PR por repo + configurar la branch policy | Scripts, `.claude/settings.json`, YAML de pipeline. Requiere **Infra** |
| **E: Agente revisor de PRs** (Fase 5) | Piloto en Feline | 1 PR en Feline + variable group secreto | YAML de pipeline. Requiere **Infra** |
| **F: Proceso** (Fase 6) | Plantilla de PR y trazabilidad | 1 PR por repo (o junto con D) | `.azuredevops/` |

B tiene que entrar antes que C, para que el maestro arranque desde una versión ya corregida. Conviene tomar como base la copia de Feline (la más nueva), aplicarle B y portar el resultado a Dragonfish dentro de su propio PR de B.

#### Estado de la etapa B (ramas `p42005---Organic.Feline--MejorasEnLosTests` y `p42005---Organic.Dragonfish--MejorasEnLosTests`)

Aplicado, además de lo descripto en las fases 1 y 2:
- **A sumada a B:** renombres `TestU_*` → `Tests_*` (Feline) y `Test_Colorytalle_…` → `Tests_Colorytalle_…` (Dragonfish).
- **Unificación del runner de `Organic.Tests.Unit` en Dragonfish:** `mainTest.prg` agrega `goDovfpTestInit.SeteosBasicos()` y `_screen.Zoo` sin aplicación, igual que Core, Drawing, Feline, ZL y Generator. Con eso se eliminó la excepción `[Dragonfish]` de los agentes.
- **Formato preferido de métodos de test:** `Test_<Metodo>_Debe<X>_Cuando<Y>` (Core y .NET). Dado-Cuando-Entonces y nombre simple siguen aceptados, y los existentes no se renombran.
- **Feline `claude.md` → `CLAUDE.md`:** nombre que busca Claude Code. En un sistema de archivos que distingue mayúsculas, `claude.md` no se carga. Se le agregaron las mismas convenciones que al de Dragonfish.

#### Replicar en Organic.Core y Organic.ZL (después de cerrar B)

Juan crea las ramas y se aplica lo mismo que en B (agentes idénticos, docs de proyecto sin contradicciones, `AGENTS.md` de `Organic.Tests.Unit`), más lo propio de cada solución:
- **ZL:**
  - renombrar `claude.md` → `CLAUDE.md` (en dos pasos, porque `core.ignorecase = true`: `git mv claude.md claude.tmp.md` y `git mv claude.tmp.md CLAUDE.md`);
  - revisar el `Organic.Tests/` viejo que convive con `Organic.Tests.Autobuild` y `Organic.Tests.Unit` (tiene su propio `AGENTS.md`).
- **Core:**
  - `.github/instructions/testing.instructions.md` todavía muestra `DEFINE CLASS Test_MiModulo AS TestCase` y `PROCEDURE`, de antes de `Tests_` y `FxuTestCaseDovfp`; hay que alinearlo con NOMENCLATURA DE TESTS;
  - `vfp-coding-standards.instructions.md` pide `_PascalCase` para los métodos protegidos, pero el código no lo usa y los agentes no lo exigen: decidir si se elimina esa regla;
  - `Organic.Tests.Unit/tests/zTestLibreriasEditorDeTextoPlano.prg`: test dovfp sin entorno con nombres legacy (`zTest*`); se renombra, no se mueve (**hecho**: `Tests_LibreriasEditorDeTextoPlano.prg`).

**Estado (aplicado en las ramas `p42005-Organic.Core--MejorasEnLosTests` y `p42005-Organic.ZL--MejorasEnLosTests`, sin commit):**
- **Agentes:** los 4 quedaron idénticos en Feline, Dragonfish, Core y ZL (verificado con `diff -r`). Se corrigió además en las 4 copias que `Organic.Tests.Autobuild/Tests/` tampoco existe todavía en ZL.
- **ZL:**
  - `claude.md` → `CLAUDE.md`, con estructura Autobuild/Unit, convenciones de tests, métodos y guardián, y nombres reales de los agentes;
  - el `Organic.Tests/AGENTS.md` viejo se movió a `Organic.Tests.Autobuild/AGENTS.md` y se reescribió; la carpeta `Organic.Tests/` ya no tiene archivos versionados;
  - nuevo `Organic.Tests.Unit/AGENTS.md`.
- **Core:**
  - `CLAUDE.md` actualizado;
  - las 7 guías de `.github/` que importa ya no mencionan `Organic.Tests/`, `AS TestCase` ni `PROCEDURE Test`;
  - se quitó la regla `_PascalCase`: los métodos protegidos también van en PascalCase;
  - se reescribió `Organic.Tests.Autobuild/AGENTS.md`, conservando el playbook de paralelismo y rojos;
  - nuevo `Organic.Tests.Unit/AGENTS.md`.
- **Pendiente** (código, fuera de esta rama de docs):
  - ~~renombrar `zTestLibreriasEditorDeTextoPlano.prg` de Core~~ **hecho** en esta rama: `Tests_LibreriasEditorDeTextoPlano.prg`, métodos `Test_*`;
  - clases `Test_*` en singular que ya existen en Core (`Organic.Tests.Unit/tests/`, `Organic.Tests.Autobuild/Tests/`) y en ZL (`Organic.Tests.Unit/Tests/Test_MdaIncMda.prg`, `Test_ZlServiciosLote.prg`): renombrarlas a `Tests_*` en otra rama (decisión de Juan), como se hizo en Feline y Dragonfish.

#### Decisión pendiente para la etapa C

Hoy los comandos (`.claude/commands/`) y las skills (`.claude/skills/`) existen solo en Dragonfish. En C hay que decidir:
- sincronizar a todas las soluciones los que aportan un flujo propio (p. ej. `fix-vcx-loadreference`, `release-notes`);
- eliminar los que duplican al agente `test-engineer` (`test-generation`, `test-coverage`).

### Fase 0: Correcciones inmediatas (≤ 1 día)

| # | Acción | Archivos | Resp. | Hecho cuando |
|---|---|---|---|---|
| 0.1 | Renombrar `TestU_ComponenteStockPrecargaCombinaciones` → `Tests_ComponenteStockPrecargaCombinaciones` (clase y archivo) | Feline `Organic.Tests.Autobuild/Tests/` | Dev | `dovfp test` lo descubre con el nombre nuevo |
| 0.2 | Renombrar `TestU_ModeloMoneda` → `Tests_ModeloMoneda`. El borrado que aparece en `merge_bug16136_master` (`051e5dbc`) es de una rama de prueba y no está en ninguna otra rama remota, así que no hay que contar con él | Feline | Dev | No queda ningún `TestU_*` en master |
| 0.3 | Renombrar `Test_Colorytalle_FactoryServicioProducto` → `Tests_Colorytalle_FactoryServicioProducto` | Dragonfish `Organic.Tests.Unit/tests/` | Dev | Ídem |
| 0.5 | (Opcional) Corregir la errata `zTetsComponenteFiscalEnComprobantesDeVentas.prg` | Feline `Tests.Legacy/Ventas/test/` | Dev | Avisar del cambio de nombre en el log del pipeline |

### Fase 1: Una sola fuente de verdad (≈ 2-3 días)

Objetivo: que **ningún** documento contradiga a `test-engineer.md`. Los documentos secundarios no repiten la regla: la resumen en una línea y remiten a la fuente.

| # | Acción | Resp. | Hecho cuando |
|---|---|---|---|
| 1.1 | Reescribir la sección de framework de Dragonfish `Organic.Tests.Autobuild/CLAUDE.md:12-18` con la tabla 4.1 (o reemplazarla por un enlace) | R | `grep -n "Test_\*\|AS FxuTestCase \*\*sin\*\*"` no encuentra nada |
| 1.2 | Corregir o deprecar los documentos que muestran `Test_ AS TestCase` / `PROCEDURE` (lista en el Anexo B) | R | `grep -rn "AS TestCase" .github .claude Organic.*/*.md` da 0 resultados |
| 1.3 | **Corregir el modelo de proyectos de test en los agentes (ver 2.4):**<br>(a) reescribir la "Tabla de testing" de `test-engineer.md` con una columna o fila por proyecto (`Organic.Tests.Autobuild`: entorno, `mainTest.prg`, `Tests.Legacy/` + `Tests/`, `.legacy-tests-build/`, `SetupRegistry`, `ServicioDatosProxy`, fixtures; `Organic.Tests.Unit`: sin entorno, `mainTestU.prg`, solo `Tests/`)<br>(b) agregar el árbol de decisión de 4.1 "Primero se elige el proyecto"<br>(c) quitar la nota ¹ "la carpeta FoxUnit todavía no existe"<br>(d) actualizar los runners (`dovfp test Organic.Tests.Unit/Organic.Tests.Unit.vfpproj` y `dovfp test Organic.Tests.Autobuild/Organic.Tests.Autobuild.vfpproj`)<br>(e) reemplazar `Organic.Tests/` por el proyecto que corresponda en los cuatro agentes y en `CLAUDE.md` / `AGENTS.md` / `copilot-instructions.md`<br>(f) aclarar que el modelo admite **más proyectos de test en el futuro**: la regla es "un proyecto por nivel de entorno", no una lista cerrada | R | `grep -c "Organic.Tests/"` da 0 en `.claude/agents`; la tabla tiene los dos proyectos; un agente consultado "¿dónde va un test de X sin entorno?" responde `Organic.Tests.Unit/Tests/Tests_X.prg` |
| 1.3b | Agregar a `Organic.Tests.Unit/` un `AGENTS.md` (hoy no tiene) con su propósito: sin entorno, solo dovfp, `FxuTestCaseDovfp`, `goDoVfpMock`, sin `_Screen.zoo`. Revisar el de `Organic.Tests.Autobuild/AGENTS.md` para que describa los dos contenidos (legacy y dovfp con entorno) | R | Los dos proyectos tienen un `AGENTS.md` coherente con 4.1 |
| 1.4 | Feline `test-engineer.md`: unificar la regla 2.0 (`:1127`) con la tabla final (`:1476`, `:1493`), para que la tabla también muestre `zTest<Tipo>_<Nombre>` en las clases nuevas | R | La regla aparece una sola vez y la tabla remite a ella |
| 1.5 | Arreglar el mojibake de Feline `.github/instructions/testing.instructions.md` (`DESPUÃ‰S`, `MÃ©todo`) | Dev | El archivo se lee bien en UTF-8 |
| 1.6 | Dragonfish `.claude/commands/auditoria/code-audit-comprehensive.md:63`: reemplazar "camelCase para métodos/vars" por "PascalCase en métodos, notación húngara en variables" | R | Deja de contradecir a `CLAUDE.md` |
| 1.7 | Quitar del agente las referencias a modelos híbridos que no existen (`zTestEntColorYTalleCliente.prg`, `zTestModeloMockAccesoDatosEjercicio.prg`, `zTestModeloMockColaboradorColorYTalleBusqueda.prg`) o reemplazarlas por archivos reales | R | Glob encuentra cada archivo citado |

### Fase 2: Completar los roles (≈ 2 días)

| # | Agente | Agregado |
|---|---|---|
| 2.1 | `test-engineer` | La sección **4.2 Nombres prohibidos** y la tabla 4.1 con la columna "clase efectiva". |
| 2.2 | `test-engineer` | **Checklist obligatorio antes de crear o renombrar un archivo de test:** (1) ¿legacy o dovfp? (2) ¿Unit o Autobuild/Tests? (3) el nombre pasa la regex `^(zTest[A-Za-z]*_?[A-Za-z0-9_]+\|Tests_[A-Za-z0-9_]+)$` y es coherente con la herencia (4) archivo = clase (5) ningún método empieza con `Test` si no es un test. |
| 2.3 | todos | **Regla anti-plantilla:** "Si tomás un archivo existente como modelo, copiá la *estructura*, nunca el *nombre* ni el *encabezado*. Antes de copiar, validá el nombre del modelo contra la regla. Si no la cumple, avisá y no lo propagues." |
| 2.4 | todos | **Encabezados de archivo**: sin referencias a artefactos de la sesión ("reporte de entrega", "ver el plan", "según lo conversado"). Un encabezado tiene que entenderse sin la conversación. |
| 2.5 | `developer`, `refactor`, `auditor`, `test-engineer` | La convención de métodos 4.3, con la frase adicional de "se nombra por lo que devuelve". **De `merge_bug16136_master` se extrae solo el texto de los 4 `.md`** (commit `051e5dbc`); esa rama es de prueba y su código no se toma. **Ojo con los ejemplos:** el texto cita `Ent_Asiento.InstanciarEntidadAsiento()` en `ent_asiento.PRG` y `Tests/Tests_Asiento.prg`, que **no existen** en la rama real del bug (`Id41434_Bug16136_FL_…`, que solo tiene `e98a307f`). Hay dos opciones: (a) si la rama real va a incorporar ese seam, mergear el PR de B después; (b) si no, reescribir el ejemplo como ilustrativo ("p. ej., un método que solo devuelve `_Screen.zoo.InstanciarEntidad( "ASIENTO" )` se llama `InstanciarEntidadAsiento()`, no `CrearAsientoReverso()`"), sin ruta de archivo. Un agente que lee una referencia a un archivo inexistente la busca, no la encuentra e improvisa (pasa lo mismo con 1.7). |
| 2.6 | `auditor` | Checklist de nombres (tests y métodos) con severidad: nombre de test fuera de convención = 🟡; `Obtener` que devuelve una instancia nueva = 🟡; nombre que describe al llamador = 🔵. |
| 2.7 | `test-engineer` / `developer` | **Autoverificación al terminar:** antes de dar la tarea por cerrada, el agente corre el validador de la Fase 4 (o el grep equivalente) y muestra el resultado. |
| 2.8 | todos | **Guardián de la convención, sin bloquear** (ver 6.1): el agente **siempre** escribe dentro de la convención, aunque el código que lo rodea no la cumpla. Si en un archivo que lee o toca durante la tarea detecta un desvío escrito por otra persona (o por otro agente), **no lo corrige por su cuenta ni lo imita**: lo informa en una sección **"Observaciones de convención"** al final de su respuesta, con archivo, qué regla no cumple, el nombre sugerido y la severidad. Solo lo corrige si el usuario lo pide o si el archivo ya es parte del cambio. |

### Fase 3: Maestro en Organic.Core, sincronización y deprecación de Copilot (≈ 3 días)

Supuestos: el maestro vive en **Organic.Core** (no en un repo `Organic.Agents`) y **se deja de mantener Copilot**. La fase solo toca agentes y agrega el script de sincronización; no toca código ni el pipeline de build.

#### 3.A Qué se sincroniza y qué no

| Se sincroniza (idéntico en todos los repos) | No se sincroniza (propio de cada repo) |
|---|---|
| `.claude/agents/{developer,test-engineer,auditor,refactor}.md`: ya son multi-solución, con etiquetas `[Feline]`, `[Dragonfish]`, etc. y detección de la solución activa | `CLAUDE.md`, `Organic.*/AGENTS.md`, `.claude/settings.json` |
| `.claude/commands/**` y `.claude/skills/**`, si se decide unificarlos (hoy solo existen en Dragonfish) | Código, tests, pipelines |
| Las guías que los agentes citan y hoy están en `.github/instructions/*.md` (`vfp-development`, `testing-parallel`, `dovfp-build`), movidas a `.claude/instructions/` | — |
| `.claude/agents/.sync-version`: versión y hash del maestro | — |

**Antes de borrar `.github/`, revisar las referencias.** La tabla de soluciones de los agentes cita `.github/instructions/*.md`. Por eso esas guías se mueven a `.claude/instructions/` (y entran en la sincronización), y se actualizan las referencias en el mismo PR. Recién después se eliminan `.github/agents/`, `.github/prompts/`, `.github/instructions/` y `.github/copilot-instructions.md`.

#### 3.B Cómo funciona la sincronización

**Regla:** los agentes **se editan solo en Core**. En los demás repos son copias de solo lectura.

```
          PR "agentes" en Organic.Core
                    │  (revisión y merge a master)
                    ▼
   Pipeline "agents-sync" en Core
   (trigger: master, paths: .claude/agents/**, .claude/instructions/**, ...)
                    │  ejecuta Sync-Agents.ps1
                    ▼
   Para cada repo destino (Feline, Dragonfish, Drawing, Generator, ZL):
     1. clona master (shallow)
     2. crea la rama  agents/sync-<versión>
     3. copia los archivos del maestro y escribe .sync-version
     4. si no hay diferencias → no hace nada
     5. commit + push + crea el PR en ese repo (az repos pr create)
        con título "Sincronización de agentes <versión>", el CHANGELOG
        del maestro en la descripción, y el responsable del repo como revisor
                    ▼
   Cada equipo revisa y aprueba su PR (no se mergea solo)
```

**¿Cuándo se ejecuta?** Automáticamente, al mergear en `master` de Core un cambio dentro de las rutas sincronizadas. También se puede correr a mano (`Run pipeline` o localmente con `Sync-Agents.ps1 -Targets Feline`).

**¿Quién crea los PRs de cada repo?** El pipeline de Core, con la identidad del Build Service (`$(System.AccessToken)`). Esa identidad necesita en cada repo destino los permisos *Contribute*, *Create branch* y *Contribute to pull requests*: es lo único de esta fase que depende de **Infra**. Mientras no estén, el mismo script corre localmente con el `az` CLI de R y crea los PRs con su usuario. Se recomienda **empezar así** y automatizar después.

**¿Y si alguien mejora un agente trabajando en Feline?** Es lo que pasó con la rama del bug 16136: la mejora aparece mientras se trabaja en un repo de negocio. Hay dos caminos:

1. **Recomendado:** abrir el PR directamente en Core con el cambio del `.md`. El script lo propaga a Feline y a los demás.
2. **Atajo:** editar el `.md` en la rama de Feline para probarlo y, antes de mergear, ejecutar `Sync-Agents.ps1 -Promote -From Feline`. Esto copia esos archivos a una rama de Core y abre ahí el PR. El cambio de `.claude/agents` se quita del PR de Feline, que lo recibe después por la sincronización normal.

**¿Cómo se evita que alguien edite la copia y se desfase?** Cada repo destino tiene un paso liviano en el pipeline (o un hook de la Fase 4) que compara el hash de los archivos con `.sync-version`. Si no coincide, **advierte** "los agentes se editan en Organic.Core; usá `-Promote`". Además, cada archivo sincronizado lleva una línea de encabezado: `<!-- Copia sincronizada desde Organic.Core: no editar acá -->`.

**Core también es destino de sí mismo.** El maestro está en `Organic.Core/.claude/agents/`, que a la vez es la copia que usan los agentes cuando se trabaja en Core, así que no hace falta una carpeta aparte. Si el pipeline de build de Core no debe dispararse por cambios de documentación, se agrega `paths: exclude: .claude/**` a su trigger.

#### 3.C PRs de la fase

| PR | Repo | Contenido |
|---|---|---|
| C1 | Organic.Core | Maestro (copiado de Feline después de B), `.claude/instructions/`, `Sync-Agents.ps1`, `azure-pipelines-agents-sync.yml`, `CHANGELOG-agentes.md` |
| C2…C6 | Feline, Dragonfish, Drawing, Generator, ZL | Los genera el script: archivos sincronizados + `.sync-version` + borrado de `.github/agents`, `.github/prompts`, `.github/instructions` y `copilot-instructions.md` |

| # | Acción | Hecho cuando |
|---|---|---|
| 3.1 | Maestro en `Organic.Core/.claude/` con `CHANGELOG-agentes.md` | PR C1 mergeado |
| 3.2 | `Sync-Agents.ps1` con los parámetros `-Targets`, `-DryRun` (muestra el diff sin crear nada), `-Promote -From <repo>` y `-Local` (usa `az` CLI del usuario) | `-DryRun` contra los 5 destinos muestra solo las diferencias esperadas |
| 3.3 | Pipeline `agents-sync` en Core (trigger por rutas) | Un cambio de prueba genera los PRs en los destinos |
| 3.4 | Paso que verifica el hash en cada destino (advertencia) | Si se edita una copia, aparece el warning |
| 3.5 | Deprecación de Copilot: mover las guías citadas, actualizar referencias y borrar `.github/agents|prompts|instructions` + `copilot-instructions.md` | `grep -rn "\.github/" .claude` da 0 resultados |

### Fase 4: Validación determinista para código con IA y sin IA (≈ 3 días)

Esta fase es la que cubre **lo que se escribe sin IA**. Un documento solo guía a quien lo lee; una validación corre siempre.

**4.1 Script `.azure-pipelines/Test-NamingConventions.ps1`** (igual en todas las soluciones, distribuido con el maestro de la Fase 3):

- Recorre `Organic.Tests.Unit/Tests/**`, `Organic.Tests.Autobuild/Tests/**` y `Organic.Tests.Autobuild/Tests.Legacy/**`. Lee los `.prg` en **Windows-1252**.
- Por archivo valida:
  - nombre del archivo = nombre de la clase de `define class`;
  - prefijo según la carpeta: `Tests_` en `Tests/`, `zTest` en `Tests.Legacy/`;
  - herencia según el prefijo: `FxuTestCaseDovfp` / `FxuTestCase` / `FxuTestListadosOrganic`;
  - lista de prohibidos de la sección 4.2;
  - métodos `Test_*` declarados con `function`;
  - **reglas por proyecto**: en `Organic.Tests.Unit` es error cualquier `zTest*`, `FxuTestCase` o carpeta `Tests.Legacy/`. Es *warning* el uso de `_Screen.zoo`, `goServicios.`, `goParametros.` o `goRegistry.`, porque indica que el test necesita el entorno y va en `Organic.Tests.Autobuild`.
- Modo `-OnlyChanged` (archivos del diff contra `origin/master`), para no fallar por la deuda histórica. Modo `-Report`, para el inventario completo.
- Reutiliza el descubrimiento de `.azure-pipelines/validate-test-completeness.ps1` (`dovfp test -test_discover 1 -test_format json` + `Get-JsonBlockFromConsoleOutput`) para cruzar con las clases que dovfp realmente descubre.

**4.2 Dónde corre:**

| Punto | Para quién | Cómo |
|---|---|---|
| Hook `PostToolUse` de Claude Code | IA | En `.claude/settings.json`, matcher `Write\|Edit` sobre `Organic.Tests.*`. Ejecuta el script con `-Path <archivo>` y, si falla, devuelve el error al agente para que lo corrija en el momento |
| Hook `pre-commit` (opcional, vía `core.hooksPath`) | Personas | Corre `-OnlyChanged`. Se puede saltear con `--no-verify`, así que es una ayuda, no un control |
| **Pipeline de PR** (build validation en la branch policy de `master`) | Todos | Paso liviano que no compila y corre `-OnlyChanged`. **Arranca en modo advertencia**: publica el resultado como warning y comentario en el PR, sin fallar. Después de unas semanas sin falsos positivos, se puede pasar a bloqueante solo para las reglas inequívocas (prefijo y herencia). Coincide con el enfoque no restrictivo de 6.1 |

**4.3 Extensiones posteriores** (las mismas reglas baratas sobre el diff): `catch` vacío, rutas absolutas `C:\`, `PUBLIC`, `procedure` en tests dovfp y acentos rotos (mojibake) en `.prg`.

**4.4 Linter semántico de Asistente VFP Zoo** (pendiente: se activa después de que el equipo pruebe la
extensión; ver `.docs/plan.md` del repo `Asistente-vfp-zoo`, sección "Postergados"):

- **Qué agrega:** las reglas que necesitan entender el código y no se pueden validar con una regex:
  - tipos de argumento y de asignación (`T1`, `T2`);
  - literales de fábrica sin clase (`D4`);
  - `OF lib.prg` incorrecto (`D5`);
  - `NOTE` que no coincide con la firma (`N1`–`N6`);
  - variables no declaradas (`L1`);
  - más argumentos que parámetros en `dodefault()` (`A1`).

  Son las mismas reglas que el desarrollador ve en el editor, con la misma severidad.
- **Cómo corre:** `node dist/lint.js --root <solución> --only-changed --format json`, como paso del mismo pipeline
  de PR de 4.2:
  - en modo advertencia;
  - solo sobre los archivos del diff contra `origin/master` (igual que `-OnlyChanged`, sin archivo de baseline);
  - un script publica cada hallazgo como thread del PR, con el mismo mecanismo de 5.3.
- **Hook `PostToolUse`:** el agente recibe los diagnósticos del archivo que acaba de editar, por la línea de
  comandos o con la herramienta `organic_diagnostics` del MCP.
- **Requisitos para Infra:**
  - Node en el agente de build;
  - las fuentes de los repos hermanos o los `.symbols` de los paquetes (`dovfp restore`);
  - cache del índice entre ejecuciones (sin cache, ~27 s por ejecución);
  - una forma de distribuir `dist/lint.js`: Azure Artifacts o desde el `.vsix` publicado.
- **Relación con 4.3:** las extensiones de 4.3 que dependen del significado del código (por ejemplo, `PUBLIC`
  dentro de métodos) pueden ser reglas del linter, así también se ven en el editor.

### Fase 5: Revisión de PRs con un agente (≈ 1 semana, piloto)

| # | Acción |
|---|---|
| 5.1 | Pipeline `azure-pipelines-pr-review.yml`, disparado como build validation **no bloqueante**. Obtiene el diff del PR contra `master` y ejecuta Claude Code en modo headless (`claude -p` con `--agent auditor` o un prompt que cargue `.claude/agents/auditor.md`) acotado a los archivos del diff. |
| 5.2 | **Alcance acotado** para que el agente sea preciso y barato: convención de tests (4.1 y 4.2), convención de métodos (4.3), notación húngara, `catch` vacíos, rutas duras, código en `Organic.Generated/` y archivos `.prg` con encoding roto. |
| 5.3 | El resultado se publica como **comentarios en el PR** con la API REST de Azure DevOps (`/pullRequests/{id}/threads`), uno por hallazgo, con archivo, línea y severidad. |
| 5.4 | Seguridad y costos: API key en un variable group secreto; el agente con permisos de **solo lectura** (`--allowedTools Read,Grep,Glob`); tope de archivos y tokens por PR; no correr en PRs de generados masivos (`adncli`). |
| 5.5 | Piloto de 2-3 semanas en Feline. Medir hallazgos útiles contra falsos positivos y recién después decidir si se extiende a Dragonfish o si algún hallazgo pasa a bloquear. |
| 5.6 | **Contexto semántico con el MCP de Asistente VFP Zoo** (versión 0.4.2 de la extensión). Si se registra en el pipeline (`claude mcp add organic -- node dist/mcp.js --root <solución>`), el agente puede consultar sin `grep`: referencias reales (`organic_find_references`), jerarquía y overrides, llamadas (`organic_call_hierarchy`), el tipo en una posición (`organic_type_at`) y los diagnósticos del archivo (`organic_diagnostics`). Mismos requisitos que 4.4 (Node, fuentes o `.symbols`, cache). Las herramientas son de solo lectura; hay que sumarlas a `--allowedTools` de 5.4 (`mcp__organic__*`). |

### Fase 6: Trazabilidad y proceso (continuo)

| # | Acción |
|---|---|
| 6.1 | **Plantilla de PR** (`.azuredevops/pull_request_template.md`) con un checklist corto: ☐ nombres de tests según la convención ☐ métodos nuevos nombrados por lo que hacen ☐ ¿se usó IA? (sí/no y qué agente) ☐ `dovfp build -build_force 1` + tests en verde. |
| 6.2 | Conservar el trailer `Co-Authored-By` en el squash: que el mensaje del PR lo incluya (el agente lo agrega al redactar la descripción) o usar una etiqueta de PR `IA`. |
| 6.3 | Cada corrección hecha por una persona sobre código de un agente (como `CrearAsientoReverso` → `InstanciarEntidadAsiento`) se registra como **regla con contraejemplo** en el maestro de agentes: es lo que ya hiciste en la rama 16136. Formalizarlo como paso del proceso. |
| 6.4 | Revisión mensual de los hallazgos del validador y del agente revisor para detectar reglas que faltan. |

---

## 6. Recomendaciones específicas para el código escrito sin IA

### 6.1 Evaluación: ¿conviene que los agentes adviertan cuando una persona no sigue la convención?

**Sí, conviene, siempre que el agente observe y no bloquee.** Las razones:

- **Es el punto exacto donde falló el caso `z_`.** El segundo agente encontró un archivo fuera de convención y lo copió. Con esta regla, la secuencia habría sido otra: "veo `z_TestU_ModeloMoneda`, no cumple 4.2; escribo `Tests_ComponenteStockPrecargaCombinaciones` y aviso que el modelo tiene un nombre incorrecto".
- **Cuesta casi nada.** Es texto en los agentes, sin infraestructura, y funciona desde el día en que se mergea.
- **Cubre a las personas sin cambiarles el flujo.** Cada vez que un desarrollador usa un agente sobre código propio (para un bug, un refactor o un test), recibe la observación sobre lo que escribió a mano.
- **No reemplaza al validador de la Fase 4.** El agente solo ve lo que lee durante la tarea, y una persona que no usa agentes nunca recibe la advertencia. Por eso las dos cosas se complementan: el agente advierte sobre lo que toca y el pipeline cubre todo el diff.

**Cómo debe comportarse el agente** (regla 2.8):

| Situación | Qué hace |
|---|---|
| Escribe código o archivos nuevos | **Siempre** sigue la convención, aunque los archivos vecinos no la cumplan. No imita un desvío |
| Encuentra un desvío en un archivo que **es parte del cambio** pedido | Lo corrige y lo explica en el resumen. Si corregirlo implica renombrar una clase de test, avisa antes, porque cambia el nombre en el log del pipeline |
| Encuentra un desvío en un archivo que **solo leyó** como contexto | **No lo toca.** Lo agrega a "Observaciones de convención" con el nombre sugerido |
| El desvío es un estilo histórico permitido (legacy `zTestX` sin tipo, `ztest_X`) | **No lo informa.** La regla 2.0 dice "no renombrar clases existentes por esto solo", y advertir sobre cientos de archivos legacy sería ruido |
| Encuentra muchos desvíos del mismo tipo | Los agrupa en una línea ("12 archivos con X; ver `Test-NamingConventions.ps1 -Report`") en lugar de listarlos uno por uno |

**Severidades sugeridas en las observaciones:**
- 🟡 Nombre o herencia que contradice la convención: `z_`, `TestU_`, `Test_` en clase, `zTest*` en `Organic.Tests.Unit`, `Obtener` que devuelve una instancia nueva.
- 🔵 Mejora: un método nombrado por quien lo usa, un helper con prefijo `Test`.

**Límites para que no moleste:**
- Solo en archivos tocados o leídos durante la tarea; no sale a buscar desvíos.
- Como máximo unas 5 observaciones por respuesta; el resto va resumido.
- Nunca interrumpe la tarea pedida: las observaciones van al final.

El agente `auditor` es la excepción: ahí sí busca activamente y reporta todo, porque es su rol.

### 6.2 Otras medidas para el código escrito sin IA

1. **El validador de la Fase 4 en el pipeline de PR es la única medida que alcanza a todos.** Un documento no protege a quien no lo lee.
2. **El checklist en la plantilla de PR** (6.1) hace que el revisor mire lo que hoy pasa desapercibido.
3. **El agente revisor de la Fase 5 no distingue autoría**: revisa igual un diff escrito a mano y uno generado por IA.
4. **Se puede usar el agente para validar código humano a demanda**: `/auditoria:code-audit-comprehensive` sobre los archivos del PR antes de pedir revisión. Conviene sumarlo a la plantilla como paso sugerido.
5. **Dividir los PRs grandes**: el `z_` original entró dentro de un commit de 726 archivos. Si un PR combina infraestructura (renombrar proyectos) con código nuevo (tests), conviene separarlo.

---

## 7. Orden sugerido y esfuerzo

| Orden | Fase | Esfuerzo | Impacto |
|---|---|---|---|
| 1 | Fase 0: correcciones | Bajo | Limpia los ejemplos malos que los agentes copiarían |
| 2 | Fase 1: fuente única | Medio | Elimina la causa principal (C2, C3) |
| 3 | Fase 4.1 + 4.2: validador en el pipeline de PR | Medio | Cubre IA y personas (C5) |
| 4 | Fase 2: completar roles. La regla 2.8 (guardián sin bloquear) se puede adelantar junto con la Fase 0, porque es solo texto | Bajo-medio | Evita que se repita el error (C1, C4) y empieza a advertir sobre el código escrito a mano |
| 5 | Fase 3: maestro en Core, `Sync-Agents.ps1` y deprecación de Copilot | Medio | Evita que se vuelva a desfasar (C7) y elimina la mitad de los documentos a mantener |
| 6 | Fase 6: plantilla de PR y trazabilidad | Bajo | Proceso (C6, C8) |
| 7 | Fase 5: agente revisor (piloto) | Medio-alto | Cubre lo que las regex no detectan (calidad semántica) |

---

## Anexo A: inventario de nombres en master (2026-12-05)

| Solución | Carpeta | Patrón | Cantidad | Herencia | ¿OK? |
|---|---|---|---|---|---|
| Feline | `Organic.Tests.Unit/Tests/` | `Tests_*` | 20 | FxuTestCaseDovfp | ✅ |
| Feline | `Organic.Tests.Autobuild/Tests/` (+ `Migrados/`) | `Tests_*` | 5 | FxuTestCaseDovfp | ✅ |
| Feline | `Organic.Tests.Autobuild/Tests/` | `TestU_*` | 2 | FxuTestCaseDovfp | ❌ |
| Feline | `Tests.Legacy/` | `zTest*` / `zTest_*` / `zTest<X>_*` | ~640 | FxuTestCase | ✅ |
| Feline | `Tests.Legacy/Ventas/test/` | `zTetsComponenteFiscalEnComprobantesDeVentas` | 1 | FxuTestCase | ❌ typo |
| Dragonfish | `Organic.Tests.Unit/tests/` | `Test_Colorytalle_FactoryServicioProducto` | 1 | FxuTestCaseDovfp | ❌ singular |
| Dragonfish | `Tests.Legacy/` | `zTest*` (incluye 51 `FxuTestListadosOrganic`) | 295 | FxuTestCase / FxuTestListadosOrganic | ✅ |

Otros hallazgos menores:
- Dragonfish `_Base/Test/zTestDis_ExtractoGalicia202408Importacion.prg` tiene métodos `Test_*` dentro de una clase legacy.
- Hay helpers con prefijo `Test` / `TEST_` (por ejemplo `zTestColorYTalle_DibujanteImpresion.prg:155`, `ztestaplicacioncolorytalle.prg:130`).

## Anexo B: documentos que contradicen la convención

**Dragonfish**

| Archivo | Qué dice | Acción |
|---|---|---|
| `Organic.Tests.Autobuild/CLAUDE.md:14-17` | FoxUnit: clase `Test_*`, `AS FxuTestCase` sin `Of`. Legacy: `AS FxuTestCaseLegacy OF ...` | Reescribir con la tabla 4.1 |
| `Organic.Tests.Autobuild/AGENTS.md:51,58,78` | `DEFINE CLASS TestEntidad AS FxuTestCase`, `PROCEDURE Test...`, "prefijo `Test*`" | Alinear o remitir |
| `.github/agents/test-engineer.agent.md:56-57,72,229` | `Test_MiModulo AS FxuTestCase` / `zTest AS FxuTestCaseLegacy` | Se elimina en C (3.5). En B, corregir solo si se usa mientras tanto |
| `.github/instructions/testing.instructions.md:25,67` | `DEFINE CLASS Test_… AS TestCase` | Alinear |
| `.claude/commands/test/test-generation.md:36,46-49,169,180` | `Test_… AS TestCase`, `PROCEDURE`, carpeta `Autobuild/Tests/` que no existe en Dragonfish | Alinear |
| `.claude/commands/test/test-coverage.md:41` | Ídem | Alinear |
| `.github/instructions/vfp-development.instructions.md:160` | Ídem | Alinear |
| `.claude/commands/auditoria/code-audit-comprehensive.md:63` | "camelCase para métodos/vars" | Corregir (1.6) |

**Feline**

| Archivo | Qué dice | Acción |
|---|---|---|
| `Organic.Tests.Autobuild/AGENTS.md:14-19,48,278-279` | Rutas `Organic.Tests/**`, "Clase de test: `Test_[...]`", `AS TestCase` | Alinear |
| `.github/instructions/testing.instructions.md:2,10,17,59` | `Organic.Tests/`, `Test_MiModulo AS TestCase`, mojibake | Alinear y corregir el encoding |
| `.github/copilot-instructions.md:21,81` | `Organic.Tests/` | Corregir la ruta |
| `.github/agents/refactor.agent.md:314,319` | "Renombrar clase: `zTestNombre` → `Test_Nombre`" | Se elimina en C (3.5). En B, corregir a `Tests_` |
| `.claude/agents/test-engineer.md:1127` contra `:1476,1493` | Regla 2.0 contra la tabla `zTest[Modulo]` | Unificar (1.4) |

**Ambas (`.claude/agents/*.md`)**: unas 40 menciones a `Organic.Tests/` (test-engineer 15, refactor 14, auditor 8, developer 3), y no se menciona `Organic.Tests.Autobuild/Tests/` como carpeta FoxUnit con la app viva.

## Anexo C: textos propuestos para pegar

**`test-engineer.md`, nueva subsección después de la tabla de nomenclatura:**

```markdown
#### Nombres prohibidos (verificar SIEMPRE antes de crear o renombrar un test)

El nombre se valida contra esta regla, **no contra el archivo vecino**: si el modelo que estás copiando no la cumple, no lo propagues y avisá.

- `z_*`, `TestU_*`, `TestI_*`, `Tests_U_*` → ❌ (mezclan la marca legacy con dovfp). Usar `Tests_<Modulo>`.
- Clase `Test_<X>` (singular) → ❌. La clase agrupa varios tests: `Tests_<X>`. El método sí es singular: `Test_<X>`.
- Nombre `zTest*` con `FxuTestCaseDovfp`, o `Tests_*` con `FxuTestCase`/`TestCase` → ❌. El prefijo y la herencia van juntos.
- `FxuTestCaseLegacy` escrito en un fuente → ❌ (lo genera `transform-legacy-tests.ps1`).
- Helpers que empiezan con `Test` → ❌ (el runner los puede tomar como tests).
- Ubicación: dovfp aislado → `Organic.Tests.Unit/Tests/`; dovfp con la app viva → `Organic.Tests.Autobuild/Tests/`; legacy → `Organic.Tests.Autobuild/Tests.Legacy/`.
```

**`test-engineer.md`, reemplazo del encabezado de la "Tabla de testing":**

```markdown
### Proyectos de test (uno por nivel de entorno)

La solución puede tener varios proyectos de test. El **proyecto** indica si el test carga el entorno; dentro del proyecto, la **carpeta** indica legacy o dovfp.

| Proyecto | Entorno | Contiene | Runner |
|---|---|---|---|
| `Organic.Tests.Autobuild` | Completo (`_Screen.zoo`, `goServicios`, datos, mocks globales) | `Tests.Legacy/` (legacy, `zTest*`) y `Tests/` (dovfp `Tests_*` que necesitan el entorno) | `mainTest.prg` |
| `Organic.Tests.Unit` | Ninguno | Solo `Tests/` (dovfp `Tests_*`, dependencias inyectadas o `goDoVfpMock`). **Nunca legacy** | `mainTestU.prg` |

Para elegir: si el test no necesita el entorno → `Organic.Tests.Unit` (preferido). Si lo necesita → `Organic.Tests.Autobuild/Tests/`. Legacy solo en `Organic.Tests.Autobuild/Tests.Legacy/`. El proyecto **no** se refleja en el nombre de la clase: no existe `TestU_`.
```

**Todos los agentes (salvo `auditor`), sección de reglas generales: guardián de la convención:**

```markdown
#### Convención: seguirla siempre, advertir los desvíos ajenos

- Todo lo que escribas sigue la convención (nombres de tests, proyecto y carpeta, herencia, nombres de métodos), **aunque el código de alrededor no la cumpla**. Nunca imites un desvío.
- Si en un archivo que leés o tocás durante la tarea encontrás un desvío escrito por otra persona o agente:
  - si el archivo **es parte del cambio** pedido → corregilo y explicalo (si implica renombrar una clase de test, avisá antes: cambia el nombre en el log del pipeline);
  - si solo lo **leíste** como contexto → **no lo toques**: anotalo.
- Al final de la respuesta, si hubo desvíos, agregá:

  **Observaciones de convención**
  - 🟡 `Organic.Tests.Autobuild/Tests/TestU_X.prg`: clase dovfp con prefijo `TestU_` (ver "Nombres prohibidos"). Sugerido: `Tests_X`.

- No informes los estilos legacy históricos permitidos (`zTestX`, `ztest_X`). Como máximo 5 observaciones por respuesta; agrupá el resto.
- No salgas a buscar desvíos fuera de la tarea: eso es trabajo del agente `auditor` y del validador `Test-NamingConventions.ps1`.
```

**Todos los agentes, sección de reglas generales:**

```markdown
#### Copiar estructura, no nombres

Cuando uses un archivo existente como modelo, copiá su estructura (Setup/TearDown, mocks, helpers), nunca su nombre ni su encabezado. Validá el nombre del modelo contra la convención antes de copiarlo. Los encabezados no mencionan artefactos de la sesión ("reporte de entrega", "el plan", "lo conversado").
```

**`developer.md` §1.3, agregado a la convención de la rama 16136:**

```markdown
- Un método que devuelve un objeto se nombra por **el objeto que devuelve y cómo lo devuelve** (`Obtener` = guardado, `Instanciar` = nuevo), no por la operación que hará con él quien lo llama.
```
