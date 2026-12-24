# Etapa 2: completion sin punto, document links, semantic tokens y folding

> **Plan:** esta etapa es la fase 1 (versión 0.3.0) de [plan.md](plan.md): pasos P1.1–P1.4. El anexo
> [Agregados 0.3.0](#anexo-agregados-030) suma P1.0 y P1.5–P1.8.

Repos: `Asistente-vfp-zoo` y el núcleo `../Asistente-vfp`. Requiere la etapa 1 terminada
(`etapa-1-hover-inlay-highlight-callhierarchy.md`).

## Objetivo
Llevar la ayuda al momento de escribir, no solo después de un `.`; hacer navegables las referencias a
archivos; y colorear el código según lo que cada símbolo es realmente.

## Requerimientos

### E2.1 Completion sin punto
- Hoy la completion solo se dispara en dos casos (`src/zoo/features/completion.ts`):
  - después de `.` (`memberCompletion`);
  - dentro de literales de fábrica (`factoryLiteralCompletion`).
- Agregar completion de identificador al escribir una palabra suelta, con estas fuentes en este orden:
  1. locales y parámetros del método actual (`ctx.member.locals`, `params`), con su tipo si lo tienen;
  2. propiedades y métodos de `this` / `thisform`, incluidos los heredados y los `protected`/`hidden`
     propios (la visibilidad la decide `visible()`), insertando `this.` si corresponde. Esto último es
     opcional;
  3. globales del framework: `goServicios`, las `go*` de la tabla de servicios (`svc.globals`) y
     `_screen`;
  4. clases y tipos, según el contexto del `as` (en VFP, `as` tiene dos usos distintos):
     - **`define class X as |`** (herencia): clases del índice, generados por nombre
       (`state.generatedFiles`, `src/zoo/state.ts`) y clases base de VFP (`VFP_BASE_CLASSES`,
       `../Asistente-vfp/src/core/model.ts`). **Nunca tipos primitivos.** Si la clase elegida está en
       otro archivo, se ofrece completar también `of archivo.prg` (el que espera la regla D5);
     - **`local x as |`, `lparameters p as |`, `function F() as |`** (declaración): tipos primitivos (la
       lista de `../Asistente-vfp/src/core/parser/prgParser.ts`) y clases. Esos `as` los usa
       `argTypeMismatch`, y un tipo mal escrito apaga el aviso, así que conviene que sea fácil escribirlos bien;
     - **`createobject("|")`, `newobject("|"`**: clases;
  5. procedimientos y funciones del índice, y funciones nativas de VFP (el catálogo de
     `src/zoo/data/nativeFunctions.ts`).
- `isIncomplete: true` cuando la lista se corte por tamaño. El índice puede tener decenas de miles de
  clases, así que hay que filtrar por prefijo en el servidor.
- `completionItem/resolve` para cargar la doc (`NOTE`) bajo demanda y no inflar la respuesta inicial.
- No interferir con lo que ya funciona:
  - dentro de strings, solo los literales de fábrica;
  - dentro de comentarios, nada;
  - el disparo por `.` sigue igual.

### E2.2 Document Links (`textDocument/documentLink`)
Volver clicables:
- `#include archivo.h` → el `.h`, relativo al archivo y luego a las carpetas de include del proyecto;
- `OF lib.prg` en `define class`, `local … as … of …`, `NewObject(…, "lib.prg")` → el archivo. Ya lo
  resuelve `index.filesNamed`;
- `SET PROCEDURE TO a, b ADDITIVE` y `SET CLASSLIB TO` → los archivos;
- `DO archivo` / `DO FORM formulario` → el `.prg` / `.scx`, si está indexado.

Reglas:
- Si un nombre resuelve a varios archivos, el link va al primero según la precedencia de capas, y el
  tooltip indica cuántos hay.
- No linkear lo que no exista.

### E2.3 Semantic Tokens (`textDocument/semanticTokens/full`, `/range`, `/full/delta`)
- Tipos de token, usando los estándar de VS Code para que los temas los coloreen sin configuración:
  - `class`: nombres de clase en `define class`, `as X`, literales de fábrica resueltos;
  - `method` y `property`: miembros resueltos sin heurística;
  - `variable` (local/parámetro), `parameter`;
  - `variable` + modificador `defaultLibrary` / `static` para globales `go*` y `_screen`;
  - `function` para procedimientos.
- Modificadores:
  - `declaration` en la definición;
  - `readonly` para constantes `#define`;
  - `deprecated` para miembros con `NOTE` `[Obsoleto]`.
- Solo colorear lo resuelto con certeza: un miembro heurístico no se marca como `method`.
- **Rendimiento:**
  - implementar `/range` (lo visible) y `/full/delta`;
  - reutilizar el caché por versión de documento de la etapa 1 (Document Highlight);
  - medir con los archivos más grandes de Organic.Core.
- Convivencia con la gramática TextMate:
  - los semantic tokens se pintan encima de `syntaxes/foxpro.tmLanguage.json`, que debe seguir
    funcionando sola;
  - el zoo-tool-kit también contribuye el lenguaje `foxpro`; revisar que no haya dos gramáticas
    compitiendo.
- **Configuración:** `zoo.semanticTokens.enabled` (por defecto `true`). VS Code tiene además
  `editor.semanticHighlighting.enabled`.

### E2.4 Folding y Selection Range (`textDocument/foldingRange`, `textDocument/selectionRange`)
- Hoy `language-configuration.json` no define `folding.markers`, así que VS Code pliega por
  indentación. Eso falla con código mal indentado o con continuaciones `;`.
- **Folding** exacto por estructura:
  - bloques: `define class`…`enddefine`, `function`/`procedure`…`endfunc`/`endproc`, `with`,
    `if`/`else`, `do case`/`case`, `for`/`scan`/`do while`, `try`/`catch`/`finally`,
    `text`…`endtext`;
  - bloques `NOTE` con continuaciones, `#if`…`#endif`, y grupos de comentarios `*` consecutivos
    (`kind: comment`);
  - `#region`: **no** (decidido para la 0.3.0).
- **Selection Range:** con Shift+Alt+→, expandir la selección por palabra → expresión → sentencia
  (línea lógica, con continuaciones) → bloque → método → clase.
- Se reutilizan las líneas lógicas y el scanner del núcleo (`text/logicalLines`, `text/scanner`), que
  ya ignoran strings y comentarios, y los rangos de `ParsedFile` (clases, miembros).
- Como respaldo, para cuando el servidor todavía no arrancó: agregar también `folding.markers` en
  `language-configuration.json` (`define class`/`enddefine`, `function`/`endfunc`, `procedure`/`endproc`).

## Criterios de aceptación
- Tests en `test/zoo.test.ts`:
  - E2.1: en un método, `lo` ofrece las locales que empiezan con `lo`; `this.` sigue igual; después de
    `define class X as ` ofrece solo clases (las del índice, las base de VFP y los generados, sin primitivos) y
    completa `of archivo.prg`; `local x as ` ofrece primitivos y clases; `goM` ofrece `goMensajes`;
  - E2.1, presupuesto: la completion responde en ≤ 100 ms en el archivo más grande de Organic.Core;
  - E2.2: links para `#include`, `OF lib.prg` y `SET PROCEDURE TO` en fixtures;
  - E2.3: tokens esperados para una clase de fixture (propiedad tipada → `property`, llamada a
    `Advertir` → `method`, `goMensajes` → `variable` + `defaultLibrary`); `/range` coincide con el
    tramo de `/full`;
  - E2.4: rangos de plegado para clase, métodos, `with`, `if` anidados, `text…endtext` y un `NOTE`
    con continuaciones; un `endif` dentro de un string o comentario no cierra nada; Selection Range
    desde una palabra dentro de un `if` sube por sentencia → `if` → método → clase.
- `npm test` y `npm run typecheck` en verde en los dos repos. Sin regresiones de la etapa 1.
- README: filas nuevas en la tabla de funcionalidades y configuraciones nuevas.

## Validación manual (Organic.Core)
- Escribir `lo` dentro de un método con locales → aparecen las locales; escribir `goM` → `goMensajes`.
- Ctrl+clic en `#include` y en `OF KontrolerFormBaseEmpresa.prg` → abre el archivo.
- Con un tema que distinga propiedades y métodos, `this.oMensajes.Advertir` se colorea por partes.
- Plegar un método, un `do case` y un `NOTE` largo; Shift+Alt+→ repetido desde una variable.

## Riesgos y notas
- **Completion sin punto es lo que más afecta la experiencia de escribir.** Una lista lenta o ruidosa
  molesta más que no tenerla. Medir la latencia y ordenar bien antes de publicar.
- **Semantic tokens recorre todo el documento:** sin caché ni `/range` puede trabar archivos grandes.
- **Si Call Hierarchy pasó de la etapa 1 a esta**, va primero.

---

## Anexo: agregados 0.3.0

Pasos de la fase 1 de [plan.md](plan.md) que no son de la etapa 2 original. Mismos criterios generales:
`npm test` y `npm run typecheck` en verde en los dos repos, README actualizado y presupuesto de rendimiento
cumplido.

### P1.0 Trazas de tiempo (`zoo.trace`)
- **Objetivo:** medir el presupuesto de rendimiento de [plan.md](plan.md) sin cronometrar a mano.
- **Setting:** `zoo.trace`: `"off"` (por defecto) | `"timing"`.
- **Qué registra, con `"timing"`**, en el canal de log del servidor:
  - cada request del LSP (hover, definición, completion, signature help, semantic tokens, references, …):
    `[timing] completion 42 ms mensajes.prg`;
  - cada recálculo de diagnósticos, separando el parseo, los diagnósticos del núcleo y los de cada plugin
    (incluido `argTypeMismatch`);
  - al terminar de indexar: tiempo total, archivos desde la cache y parseados, y memoria (`process.memoryUsage().rss`).
- **Dónde:** un envoltorio único en `../Asistente-vfp/src/core/lspHost.ts`, aplicado al registrar los
  handlers (`c.onHover`, `c.onDefinition`, …) y también a los del plugin (`src/zoo/zooPlugin.ts`: `onReferences`,
  `onCompletion`, …). Sin `"timing"` el costo es nulo: no se toma el tiempo.
- **Tests:** con `"timing"`, una request deja una línea `[timing]` con el nombre del handler; con `"off"`, no
  deja ninguna.

### P1.5 Continuar `NOTE … ;` al presionar Enter
- **Objetivo:** al presionar Enter en una línea `NOTE` que termina en `;`, la línea nueva sale con la sangría de
  la continuación del bloque, como en las fuentes de Organic:
  ```foxpro
  	NOTE	[Contrato] Muestra una advertencia al usuario. ;
  			Parametros: ;
  ```
- **Cómo:** `onEnterRules` en `language-configuration.json` de esta extensión. La regla aplica solo a la
  primera línea (`beforeText` que empieza con `note` y termina en `;`, sin distinguir mayúsculas). Agrega dos
  niveles respecto del `NOTE`. En las líneas siguientes, VS Code ya conserva la sangría.
- **No tocar:** las líneas de código que terminan en `;` (continuaciones comunes) ni `TEXT … ENDTEXT`, que sigue
  pendiente (H3).
- **Validación manual:** en un método de Organic.Core, escribir `NOTE [Contrato] x ;` y presionar Enter.

### P1.6 `argTypeMismatch` como información
- **Objetivo:** bajar el ruido de H5 (71 avisos reales en Dragonfish) hasta que llegue la severidad configurable
  (P3.2).
- **Cambio:** `severity: 'warning'` → `'info'` en `../Asistente-vfp/src/core/features/argumentTypes.ts`. El
  setting `zoo.diagnostics.argumentTypes` sigue igual.
- **Documentar:** la fila de `argTypeMismatch` del README.
- **Test:** el diagnóstico de un fixture sale con severidad `Information`.

### P1.7 Rename nivel 1: locales y parámetros
- **Objetivo:** F2 sobre una local o un parámetro la renombra en todo su método. El alcance es cerrado, así que
  el cambio es completo y seguro.
- **Capacidad:** `renameProvider: { prepareProvider: true }`.
- **`prepareRename`** devuelve el rango del nombre si el símbolo es:
  - una variable declarada en `local`, `lparameters` o `parameters` del método actual;
  - una variable usada como `m.nombre`.

  En cualquier otro caso responde con un mensaje claro: "Por ahora solo se renombran locales, parámetros,
  métodos y propiedades" (este último caso, con P1.8).
- **Se rechaza el método completo** si usa macros (`&`), porque un nombre armado en tiempo de ejecución no se
  puede seguir.
- **Qué cambia:** todos los usos dentro del método (declaración, lectura, escritura y `m.nombre`), con la misma
  resolución de locales de Document Highlight (`src/zoo/features/documentHighlight.ts`), que ya separa locales
  por método. Si el nombre aparece dentro de un string del método (`evaluate("lcX")`), se incluye como cambio
  **a confirmar** (ver P1.8, `changeAnnotations`).
- **Validación del nombre nuevo:** identificador válido de VFP; que no choque con otra local o parámetro del
  mismo método. Si choca, se rechaza con un mensaje.
- **Tests:** renombrar un parámetro cambia la firma, el cuerpo y los `m.`; no toca una variable homónima de
  otro método; un método con `&` se rechaza; un nombre que choca se rechaza.

### P1.8 Rename nivel 2: métodos y propiedades
- **Objetivo:** F2 sobre un método o una propiedad (en su definición o en un uso con receptor de tipo conocido)
  lo renombra en toda la familia y en sus usos, con vista previa.
- **Familia:** la definición raíz (el ancestro más alto que lo declara con fuente) más todos los overrides en
  subclases, en todas las capas con fuente. Renombrar solo un override rompería la redefinición, así que se
  renombra la familia completa.
- **Propiedades:** además de los usos, se renombran:
  - la declaración en el cuerpo de la clase (`oX = null`);
  - los métodos `oX_Access` y `oX_Assign`, si existen;
  - los `.oX` dentro de `with this`.
- **Qué incluye**, con `findReferences` de `src/zoo/features/references.ts`:
  - **cambios exactos**, aplicados sin confirmar: definición, overrides y usos con receptor de la jerarquía;
  - **cambios a confirmar** (`changeAnnotations` con `needsConfirmation: true`, que VS Code muestra sin marcar
    en la vista previa de refactor):
    - usos heurísticos (receptor de tipo desconocido);
    - strings que contienen exactamente el nombre (`PEMSTATUS(…, "Nombre", …)`, `ADDPROPERTY`, `BINDEVENT`).
- **Nunca edita** `.app`, `.symbols`, stubs, `Organic.Generated`, `Organic.Mocks` ni VCX.
- **`prepareRename` rechaza**, con un mensaje claro:
  - si la definición raíz está en un `.app` sin fuente (capas T3/T4), porque no se puede renombrar el original;
  - las clases (descartado en el plan).
- **Avisos** en la vista previa o en un mensaje antes de aplicar:
  - si hay overrides o usos en VCX, generados o mocks, se listan como "no se renombran: revisar a mano";
  - con `zoo.downstreamRoots` vacío y un método de Core o Drawing, se avisa que los repos consumidores que no
    están abiertos no se actualizan.
- **Validación del nombre nuevo:** identificador válido. No debe chocar con otro miembro de las clases de la
  familia ni de sus ancestros.
- **Tests:**
  - renombrar un método de la base cambia la definición, los overrides de dos subclases y las llamadas tipadas;
  - una llamada heurística queda como cambio a confirmar;
  - renombrar una propiedad cambia la declaración, `oX_Access` y los `.oX` en `with this`;
  - un método definido solo en `.symbols` se rechaza.
- **Rendimiento:** bajo demanda, sin presupuesto continuo. Se registra el tiempo con `zoo.trace` para
  documentarlo en el README.
