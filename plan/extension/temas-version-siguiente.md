# Temas para la versión siguiente (después de la 0.2.2)

Estado: **en registro.** El plan que salió de estos temas está en [plan.md](plan.md); cada tema lleva una
nota **Plan:** con su paso, o dice si quedó postergado o descartado. Acá van los temas que se postergan de la
0.2.2 y los que surjan cuando el equipo la pruebe. El alcance de la 0.2.2 está en [hallazgos-pruebas.md](hallazgos-pruebas.md).

Otros temas evaluados y no planificados: [pendientes-rename-formatting.md](pendientes-rename-formatting.md).

---

## V1. Índice persistente, incremental y compartido

> **Plan:** V1.5 (una sola cache para la extensión y el MCP) → paso **P4.4** (0.4.2). V1.1–V1.4: **postergados** hasta después de la prueba del equipo.

### Punto de partida
- La cache de parseo (`ParseCache` en `Asistente-vfp/src/core/index/workspaceScanner.ts`) usa como clave
  **ruta + mtime + tamaño**. Está repartida en 32 shards y solo se reescriben los shards que cambiaron.
- En cada arranque se lista cada raíz, se hace `stat` de cada archivo, se lee la cache entera y se arma el
  índice en memoria.
- Un `git checkout` solo reescribe los archivos que difieren, así que cambiar de rama ya reparsea solo esos
  archivos.
- Con los generados fuera del índice (H6 de la 0.2.2), Dragonfish arranca en ~28 s la primera vez y
  ~4 s con cache. Las mediciones están en H6.

### Dónde la cache actual no alcanza
1. **Clon nuevo, worktree nuevo, otra máquina o carpeta borrada:** todos los mtime son nuevos, así que
   hay que reparsear todo aunque el contenido sea idéntico.
2. **Herramientas que tocan el mtime sin cambiar el contenido:** reparsean sin necesidad.
3. **Cada arranque recorre todos los archivos** (listado + `stat`) y carga la cache completa.
4. **Cada desarrollador genera su propia cache**, por workspace, y otra aparte para el MCP.

### Opciones
1. **Clave por contenido (blob SHA de git).** `git ls-files -s` devuelve el SHA del blob de cada archivo
   versionado sin leerlo (~0,15 s por repo, medido en Core, Feline y Dragonfish). La cache sirve para
   cualquier clon, worktree, rama o máquina con el mismo contenido. Para los archivos modificados en el
   working tree (`git status --porcelain`, ~0,2 s) se sigue usando mtime+tamaño o el hash del contenido.
2. **Actualización por diff.** Guardar el HEAD indexado de cada repo. Al arrancar,
   `git diff --name-status <commit indexado> HEAD` + `git status --porcelain` dan la lista exacta de
   cambios, sin recorrer ni hacer `stat` del resto. Si el commit ya no existe (rebase, gc) o `git` falla,
   se vuelve al recorrido completo. Vigilando `.git/HEAD` se puede actualizar después de un pull, un merge
   o un cambio de rama sin reiniciar.
3. **Arranque desde un índice ya armado.** Guardar las clases y miembros listos para usar y cargar los
   modelos completos bajo demanda, en lugar de desempaquetar toda la cache.
4. **Índice compartido.** Que el índice de `main` lo genere CI, o que se suba o se genere en el repo, y
   cada desarrollador aplique encima solo el diff de su rama o PR.
5. **Una sola cache para la extensión y el MCP.** Hoy son dos copias: `workspaceStorage` de VS Code y
   `%TEMP%\asistente-vfp-zoo`.

### Límites a tener en cuenta
- **Los generados no están en git:** los produce adncli. Si vuelven a indexarse, mantienen la clave
  mtime+tamaño, o se identifican por la versión de adncli que los generó.
- **Carpetas `Organic.Tests.Autobuild`** (~1.500 `.prg` no versionados entre Core, Drawing, Feline y
  Dragonfish): mismo tratamiento que los generados.
- **Seis repos hermanos**, cada uno con su HEAD: el estado indexado es una tupla de commits.
- **`.symbols`, stubs y VCX** (`afterIndex`, < 1 s): no ganan con esto.
- **La clave de configuración** (`callNames`, `fallbackComments`) y la versión del parser
  (`CACHE_VERSION`) tienen que viajar con cualquier índice compartido.
- **Sin git o con git roto:** el recorrido actual queda siempre como respaldo.

### Para decidir (después de que el equipo pruebe la 0.2.2)
- ¿Se usan worktrees o varios clones? (Ahí rinden las opciones 1 y 2.)
- ¿El índice se sube al repo, se genera en el repo o lo genera CI? ¿Dónde se publica?
- ¿La extensión y el MCP comparten la misma cache?

---

## V2. Surgidos al implementar la 0.2.2

### Generados fuera del índice (H6)

> **Plan:** **Postergado** hasta después de la prueba del equipo.

Con `indexGenerated: "none"`, los generados no aparecen en Ctrl+T, Find References, subtipos ni Call Hierarchy.
Si el equipo los extraña, hay dos opciones:
- **Índice liviano de nombres:** un mapa archivo → clase. Ya existe (`generatedFiles`) y alcanza para Ctrl+T.
- **Indexado en segundo plano:** los generados en modo `headers`, después del arranque y con prioridad baja.

### Diagnóstico de tipos de argumento (H5)

> **Plan:** Severidad `information` por defecto → **P1.6**. Severidad configurable y supresión → **P3.2** y **P3.3**. Costo: se mide con `zoo.trace` (**P1.0**). Tipo en asignaciones → **P3.6**. Otras fuentes de tipo: **postergadas**.

- **Volumen:** en `Organic.Dragonfish\Organic.BusinessLogic` da 71 avisos, todos inconsistencias reales del `AS`.
  Hay que decidir si se corrige el código, si se baja la severidad a `Information` o si se apaga por repo.
- **Costo:** 8 ms por archivo en promedio y 0,8 s en el más pesado (810 líneas), en cada recálculo de
  diagnósticos. Si molesta al escribir, hay dos opciones:
  - recalcular solo las líneas cambiadas;
  - posponerlo hasta guardar el archivo.
- **Alcance:** falta definir más fuentes de tipo confiables:
  - propiedades con tipo;
  - retornos de métodos (`as Clase`);
  - servicios;
  - validar la jerarquía para parámetros de clase.

### Indentación (H3)

> **Plan:** `onEnterRules` para `NOTE … ;` → **P1.5**. `TEXT … ENDTEXT` y dueño de `language-configuration.json`: **postergados** (se decide al integrar en zoo-tool-kit).

- No reindentar dentro de `TEXT … ENDTEXT`: no se puede con `indentationRules`. Habría que hacerlo con
  `onEnterRules` o con un formateador.
- Acordar con zoo-tool-kit quién es dueño de cada clave de `language-configuration.json`, y sumar `onEnterRules`
  para continuar `NOTE … ;`.

### Clases de test (H1)

> **Plan:** **Postergado** hasta después de la prueba del equipo.

Desde un test, las clases de la aplicación van antes que las de otros archivos de test (salvo la del mismo
archivo). Si algún proyecto de tests redefine clases a propósito para reemplazarlas, habría que darles prioridad
dentro de los tests.

---

## V3. Herencia: completado y diagnósticos (pedido después de la 0.2.2)

### Completar métodos heredables al escribir `function`

> **Plan:** → **P2.1** (0.3.1). Decidido: incluye padres VCX y stubs, con el padre directo primero.

Dentro de una clase hija, al escribir `function` (o `procedure`) sugerir los métodos de la clase padre, y de
toda la cadena de herencia, que la hija **todavía no sobrescribe**. Al elegir uno se inserta la firma completa
(nombre, `lparameters` con los mismos nombres y, si hay, el `as` del retorno), con un `dodefault(...)` opcional
adentro.
- La jerarquía y los miembros ya están en el índice (lo usan subtipos, Call Hierarchy y la resolución de
  `dodefault`).
- Definir si entran los métodos de clases VCX y de stubs, y cómo ordenar (padre directo primero).

### Completar los parámetros de `dodefault()`

> **Plan:** → **P2.2**, y el aviso de más argumentos → **P2.3** (0.3.1). Decidido: parámetros de la hija recortados a la cantidad del padre.

Al escribir `dodefault(` dentro de un método sobrescrito, ofrecer como primera sugerencia los mismos
parámetros que recibió el método (`dodefault( tcParam1, tnParam2 )`), listos para aceptar.
- `resolve.ts` ya sabe a qué método del padre apunta `dodefault`; signature help puede mostrar la firma del
  padre al mismo tiempo.
- Caso a decidir: si la firma del padre tiene otra cantidad de parámetros que la de la hija, ¿se ofrecen los
  de la hija, los del padre o se avisa?

### Aviso: resultado de `dodefault()` en variable no declarada

> **Plan:** → **P2.4** (0.3.1). Decidido: cualquier asignación, severidad `information`; supresión en **P3.3**.

`lnResultado = dodefault( ... )` donde `lnResultado` no está declarada como `local` ni `private` (ni es
parámetro) en el método: mostrar el diagnóstico con subrayado y mensaje en el hover.
- Evaluar extenderlo a cualquier asignación a variable no declarada, no solo desde `dodefault`.
- Cuidar los falsos positivos: `public`, variables de un `private` en un método que llama, macros (`&`),
  `store ... to`, `m.` y propiedades (`this.x`).
- Quick fix posible: agregar la variable a la línea `local` del método.

### Errores y avisos con el mismo aspecto

> **Plan:** Formato de mensajes → **P2.5** (0.3.1). Tabla de códigos y severidad por regla → **P3.1** y **P3.2** (0.4.1).

Que todos los diagnósticos de la extensión se vean igual según su gravedad: mismo color de subrayado,
mismo ícono en el panel de problemas y el mismo formato de mensaje.
- Hoy todos pasan por `toLspDiagnostic` (`diagnostics.ts`) con `source: 'Asistente VFP'`, y el color y el
  ícono los pone VS Code según la severidad. Lo que falta unificar es el criterio:
  - una tabla única de códigos (`D1`, `D2`, `ARG_TYPE_MISMATCH` y los nuevos), cada uno con su severidad;
  - un estilo de código parejo (hoy hay `D1`/`D2` y un nombre largo);
  - mensajes con el mismo formato;
  - un setting para cambiar la severidad o apagar cada código (pendiente también en H5).

---

## V4. Propuestas según prácticas actuales (a evaluar)

Comparación con lo que ofrecen hoy las extensiones de otros lenguajes (TypeScript, C#/Roslyn,
rust-analyzer, Pylance, ESLint, Ruff). Lo que ya está cubierto no se repite; donde hay cruce con V1–V3 o con
[pendientes-rename-formatting.md](pendientes-rename-formatting.md), se indica.

### Punto de partida
- **Ya cubierto:** definición, declaración, tipo, implementación, referencias, hover, jerarquía de tipos y de
  llamadas, símbolos, CodeLens, signature help, completion, inlay hints, highlight, quick fixes y MCP.
- **Falta frente a un LSP moderno:** rename, formatting, configuración de diagnósticos por regla y
  herramientas de calidad (linter de línea de comandos, baseline, CI).
- **Especificado y sin implementar:** la [etapa 2](etapa-2-completion-links-semantic-tokens.md) (completion sin
  punto, document links, semantic tokens y folding). Ninguna de esas capacidades está en el código.

### V4.1 Diagnósticos con criterio de linter (amplía V3 "mismo aspecto" y H5)

> **Plan:** → **P3.1–P3.5** (0.4.1).

1. **Tabla única de reglas** con id estable (`ZOO001`…), severidad por defecto, categoría y link a la doc
   (`codeDescription.href` del LSP).
2. **Severidad por regla:** `zoo.diagnostics.rules: { "ZOO010": "off" | "hint" | "info" | "warning" | "error" }`.
   Reemplaza los booleanos actuales y resuelve el volumen de H5 (71 avisos en Dragonfish).
3. **Supresión en el código:** `&& zoo-disable-next-line ZOO010` y `* zoo-disable ZOO010`, con el quick fix
   "Suprimir en esta línea". Hoy la única salida es apagar la regla para todo el repo.
4. **Tags del LSP:** `Unnecessary` (atenuado) para locales sin usar y `Deprecated` (tachado) en las llamadas
   a métodos `[Obsoleto]`. El tachado ya existe en el hover y la completion; falta en el uso.
5. **Comando "Analizar workspace":** llena el panel de problemas sin abrir los archivos.

### V4.2 Linter por línea de comandos y baseline (reutiliza `headless.ts`)

> **Plan:** **Postergado.** Se diseña como paso del pipeline de PR (punto 4.4 del plan de agentes), con `--only-changed` en lugar de baseline.

`node dist/lint.js --root … [--format sarif|json|text] [--baseline .zoo-baseline.json]`
- Las mismas reglas que en el editor, sin VS Code.
- **Baseline:** registra los avisos actuales y solo falla con los nuevos. Es la forma habitual de adoptar
  reglas en código heredado (Roslyn, detekt, PHPStan).
- Salida **SARIF** para ver los avisos en las PR. Se combina con V1.4 (índice generado por CI).

### V4.3 Reglas nuevas

> **Plan:** Parcial: más argumentos en `dodefault()` → **P2.3**; variable no declarada → **P2.4**; local sin usar → **P3.4**. El resto, **postergado**.

- Variable usada y no declarada (generaliza el aviso de `dodefault()` de V3), y local declarada y no usada.
  Quick fixes: "Agregar a `local`" y "Quitar". Mismos cuidados de falsos positivos que en V3.
- Método inexistente en un receptor de tipo **conocido** (sin heurística), con "¿Quisiste decir…?" por
  distancia de edición.
- Más argumentos que parámetros en la firma (complementa `argTypeMismatch`).
- Código inalcanzable después de `return`, y bloques `if`/`for`/`do case` sin cerrar o mal cerrados, con un
  mensaje claro.
- Opcional, de estilo: `private`/`public` dentro de métodos y variables sin `m.`.

### V4.4 Rename seguro

> **Plan:** → **P1.7** (locales y parámetros) y **P1.8** (métodos y propiedades). Renombrar clases: **descartado**.

El nivel 1 de [pendientes-rename-formatting.md](pendientes-rename-formatting.md): locales y parámetros dentro
de un método. `prepareRename` rechaza el resto, y también los métodos con `&`, con un mensaje claro. Hoy F2 se
da por sentado en cualquier lenguaje.

### V4.5 Cerrar la etapa 2

> **Plan:** → **P1.1–P1.4** (0.3.0). La spec de la etapa 2 ya incluía estos agregados; se corrigió el `as` por contexto.

Implementar la spec tal como está, con tres agregados:
- el modificador `deprecated` en los semantic tokens para `[Obsoleto]`;
- `/range` desde el principio (la spec ya advierte el costo en archivos grandes);
- document links también para `DO x.prg` y `NEWOBJECT(…, "lib.prg")`.

Con semantic tokens, una variable que no resuelve a ninguna local queda sin el color de local y el error de
tipeo se ve enseguida.

### V4.6 Refactors (`refactor.*` y `source.*`)

> **Plan:** "Agregar override" se cubre con la completion de **P2.1**. El resto, **postergado**.

- **Agregar override:** la misma lista de V3, también como code action.
- **Extraer método** de una selección: `lparameters` con las locales que se leen y retorno de la que se escribe.
- **Introducir variable local** a partir de una expresión.
- **Agregar el tipo a `local`:** `local x` pasa a `local x as Tipo` con el tipo deducido, el mismo del inlay hint.
- **`source.fixAll.zoo`** al guardar (opcional): aplica los quick fixes seguros, como el `;` de D2.

### V4.7 Formateo mínimo

> **Plan:** **Postergado.**

`onTypeFormatting`: reindentar solo la línea al escribir `endif`/`endfunc`/`enddefine`/…, sin tocar
`TEXT … ENDTEXT` (cierra lo pendiente de H3). Apagado por defecto y nunca sobre el archivo completo.

### V4.8 Tests en el editor

> **Plan:** **Descartado:** zoo-tool-kit ya ejecuta los tests, con cobertura.

- **Test Explorer** (API Testing de VS Code) para `Organic.Tests.Unit`: detectar las clases y métodos `test*` y
  correrlos con dovfp.
- **Cobertura en el editor**, si dovfp o FoxUnit generan lcov o cobertura.

### V4.9 MCP

> **Plan:** → **P4.1–P4.3** (0.4.2).

- Herramientas nuevas sobre lo que ya existe: `organic_find_references`, `organic_call_hierarchy`,
  `organic_diagnostics(archivo)`, `organic_type_at(archivo, línea, col)` y `organic_resolve_service(nombre)`.
- **Resources MCP** con las convenciones (`developer.md`, reglas `NOTE`), para que el agente las lea sin
  copiarlas en el prompt.

### V4.10 Ingeniería de la extensión

> **Plan:** **Postergado**, salvo las trazas de rendimiento, que pasan a **P1.0** (0.3.0).

- **CI** (GitHub Actions): typecheck, vitest y `vsce package` en cada PR, con el `.vsix` como artefacto. Los
  `.vsix` ya están en `.gitignore` (no se versionan); se pueden publicar como Releases.
- **Trazas de rendimiento** opcionales por handler (`zoo.trace`), para medir la latencia de H5 sin hacerlo a mano.
- **Benchmarks** del indexado sobre los fixtures (`vitest bench`), para que V1 no empeore los tiempos.
- **Walkthrough** de primer uso (`contributes.walkthroughs`): elegir el producto, configurar los repos hermanos y
  el MCP.

### Orden sugerido

> **Plan:** Reemplazado por [plan.md](plan.md).

1. V4.1 + V4.2: es la base para sumar reglas sin ruido y resuelve lo pendiente de H5 y V3.
2. V4.5: la etapa 2 ya está especificada.
3. V4.3 + V4.4.
4. V4.6, V4.7 y V4.8, según lo que pida el equipo después de usar la 0.2.2.
5. V4.9 y V4.10 en paralelo, porque son de bajo riesgo.

### Para decidir
- ¿La etapa 2 quedó postergada a propósito o solo pendiente?
- ¿Se quiere un linter en CI (V4.2)? ¿Dónde corre: GitHub o Azure DevOps?
- ¿El equipo corre tests desde VS Code o solo con dovfp por consola (V4.8)?
- ¿Se renombra a mano hoy? (V4.4, misma pregunta que en pendientes-rename-formatting.)
