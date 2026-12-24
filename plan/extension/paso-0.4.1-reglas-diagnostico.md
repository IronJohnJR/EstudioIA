# Fase 3 (versión 0.4.1): reglas de diagnóstico

Repos: `Asistente-vfp-zoo` y el núcleo `../Asistente-vfp`. Requiere la fase 2 (0.3.1) cerrada. Índice:
[plan.md](plan.md). Origen: V4.1 y "Errores y avisos con el mismo aspecto" (V3) de
[temas-version-siguiente.md](temas-version-siguiente.md), y el volumen de avisos de H5.

## Objetivo
Tratar los diagnósticos como un linter moderno (ESLint, analizadores de Roslyn):
- cada regla tiene un código estable y una severidad configurable;
- un aviso puntual se puede suprimir en el código;
- se puede analizar el workspace entero.

Es la base para sumar reglas sin llenar de ruido el panel de problemas.

## Decisiones tomadas
- **Se mantienen** los códigos que el equipo ya conoce (`D1`…`D5`, `N0`…`N6`). `argTypeMismatch` pasa a `T1`
  (el código viejo se acepta como alias en settings y supresiones). Las reglas de la 0.3.1 ya nacieron con código
  corto (`A1`, `L1`).
- **Los booleanos actuales** siguen funcionando una versión como alias y se marcan como obsoletos en `package.json`.
- **La supresión** exige nombrar el código. No hay supresión "de todo".

## Tabla de reglas (estado al cerrar esta fase)
| Código | Severidad por defecto | Regla | Origen |
|---|---|---|---|
| D1 | warning | `NOTE` huérfano | núcleo |
| D2 | error | `;` final que se come la declaración | núcleo |
| D3 | information | Clase de producto que ninguna fábrica alcanza | zoo |
| D4 | warning | Literal de fábrica sin clase candidata | zoo |
| D5 | warning | `OF lib.prg` que no coincide | zoo |
| N0 | hint (tag `Deprecated`) | Declaración marcada `[Obsoleto]` | zoo |
| N1 | warning | `NOTE` sin categoría válida | zoo |
| N2 | warning | `Parametros:` no coincide con la firma | zoo |
| N3 | information | `Retorna:` incoherente | zoo |
| N4 | warning | `NOTE` dentro del cuerpo | zoo |
| N5 | information | Caracteres fuera de ASCII en el `NOTE` | zoo |
| N6 | off | Método público de clase base sin `NOTE` | zoo |
| **N7** | hint (tag `Deprecated`) | **Uso** de un miembro `[Obsoleto]` (P3.4) | zoo |
| T1 | information | Tipo de argumento (antes `argTypeMismatch`) | núcleo |
| **T2** | information | Tipo en una asignación (P3.6) | núcleo |
| A1 | warning | Más argumentos que parámetros en `dodefault()` | núcleo |
| L1 | information | Variable no declarada | núcleo o zoo |
| **L2** | hint (tag `Unnecessary`) | Local declarada y no usada (P3.4) | núcleo o zoo |

## Requerimientos

### P3.1 Registro único de reglas
- **Un módulo en el núcleo** (`../Asistente-vfp/src/core/features/rules.ts`), con una entrada por regla:
  - `code`;
  - `defaultSeverity` (`error` | `warning` | `information` | `hint` | `off`);
  - `category` (`note`, `framework`, `tipos`, `variables`, `herencia`);
  - `title` corto;
  - `docAnchor` (ancla de la fila del README);
  - `tags` opcionales;
  - `aliases` (`argTypeMismatch` → `T1`).
- **Los plugins registran sus reglas** al cargar (`zooPlugin.ts` registra `D3`…`D5`, `N*`). El registro rechaza
  códigos duplicados.
- **`toLspDiagnostic`** (`../Asistente-vfp/src/core/features/diagnostics.ts`) toma la severidad efectiva del registro
  (P3.2) y agrega `codeDescription.href` al README. Con `off`, el diagnóstico no se publica.
- **Las reglas dejan de fijar la severidad en su código:** las emisiones actuales (`severity: 'warning'` en
  `zooDiagnostics.ts`, `argumentTypes.ts`, `prgParser.ts`, `noteParser.ts`) pasan a tomar la severidad del registro.
- **Tests:** cada código emitido por las reglas existe en el registro; un código duplicado se rechaza.

### P3.2 `zoo.diagnostics.rules`: severidad por regla
- **Setting:**
  ```jsonc
  "zoo.diagnostics.rules": { "T1": "warning", "N5": "off", "L1": "hint" }
  ```
  Valores: `off` | `hint` | `information` | `warning` | `error`. Lo que no se menciona usa la severidad por
  defecto. Un código desconocido se ignora y se registra en el log.
- **Esquema en `package.json`:** `properties` con los códigos del registro y `enum` de severidades, para tener
  autocompletado en settings. El test de P3.7 asegura que coincida con el registro.
- **Alias de los booleanos** (con `deprecationMessage` en `package.json`). Un booleano en `false` equivale a `off`,
  pero si la regla también está en `rules`, gana `rules`:

  | Setting viejo | Regla |
  |---|---|
  | `zoo.note.requireCategory` | N1 |
  | `zoo.note.requireOnPublicMethods` | N6 (`true` → `information`) |
  | `zoo.note.checkAscii` | N5 |
  | `zoo.diagnostics.unreachableProductClass` | D3 |
  | `zoo.diagnostics.factoryLiteral` | D4 |
  | `zoo.diagnostics.ofLib` | D5 |
  | `zoo.diagnostics.argumentTypes` | T1 |
  | `zoo.diagnostics.dodefaultArguments` | A1 |
  | `zoo.diagnostics.undeclaredVariables` | L1 |
- **Recomendación para el equipo** (va en el README): definir las severidades en el `.code-workspace` o en
  `.vscode/settings.json` versionados, para que todos vean lo mismo.
- **Tests:** `rules` cambia la severidad; `off` no publica; un booleano en `false` apaga; `rules` gana sobre el
  booleano; el alias `argTypeMismatch` funciona.

### P3.3 Supresión en el código
- **Sintaxis** (comentarios VFP; los códigos, separados por coma o espacio; sin distinguir mayúsculas):
  ```foxpro
  * zoo-disable-next-line T1, L1
  this.Metodo( lnValor )
  lnTotal = 0   && zoo-disable-line L1
  * zoo-disable T1        (desde acá hasta "* zoo-enable T1" o hasta el final del archivo)
  * zoo-enable T1
  ```
  `&& zoo-disable-next-line …` en una línea propia también vale.
- **Sin códigos no suprime nada:** se emite un aviso `information` que pide nombrar el código.
- **Dónde:** un filtro único en el núcleo, aplicado a todos los diagnósticos del documento antes de publicarlos,
  usando el scanner de líneas (`text/scanner`) para leer solo comentarios reales. Nunca suprime `D2`, porque es un
  error de compilación.
- **Quick fix** en cada diagnóstico suprimible:
  - "Suprimir `<código>` en esta línea": inserta `* zoo-disable-next-line <código>` arriba, con la misma
    indentación;
  - si ya hay una línea `zoo-disable-next-line`, le agrega el código.
- **Tests:** cada forma de la sintaxis suprime solo el código nombrado; `zoo-enable` corta el rango; un
  comentario dentro de un string no suprime; el quick fix agrega la línea o el código.

### P3.4 Tags en los usos: `N7` (obsoleto) y `L2` (local sin usar)
- **`N7`:** llamada a un método o acceso a una propiedad cuyo `NOTE` tiene `[Obsoleto]`, resuelto sin heurística.
  Severidad `hint` con tag `Deprecated`: VS Code lo muestra tachado. Mensaje: `Obsoleto: Clase.Metodo está marcado como [Obsoleto].`
- **`L2`:** variable de `local` (o parámetro de `lparameters`) que no se usa en el método. Severidad `hint` con tag
  `Unnecessary`: VS Code la muestra atenuada.
  - **Los parámetros no se marcan**, porque la firma puede venir de un override.
  - **No se marca nada** si el método usa macros (`&`) o `evaluate()` con strings.
  - Quick fix: "Quitar `lnX` del `local`".
- **Tests:** llamada tipada a un `[Obsoleto]` → `N7`; llamada heurística → nada; local sin uso → `L2`; local usada
  solo en un `&` → nada.

### P3.5 Comando "Analizar workspace"
- **Comando:** **Zoo VFP: Analizar workspace**. Calcula los diagnósticos de todos los `.prg` del proyecto activo y
  de los proyectos referenciados (capa T1) y los publica, sin abrir los archivos. No incluye las capas T2–T4,
  `Organic.Generated` ni `Organic.Mocks`.
- **Progreso** con notificación cancelable. Usa el parseo que ya está en el índice o en la cache.
- **Comando complementario:** **Zoo VFP: Limpiar diagnósticos del workspace**. Los archivos abiertos conservan los
  suyos.
- **Rendimiento:** bajo demanda. Se registra la duración con `zoo.trace` y se documenta la de Dragonfish en el README.

### P3.6 `T2`: tipo en una asignación
- **Regla:** `variable = expresión`, donde la variable tiene tipo declarado (`local lcX as Character`, o parámetro
  con `as`) y la expresión tiene un tipo inequívoco distinto:
  - un literal (`"…"`, número, `.T.`, fecha);
  - otra variable con `as`;
  - una llamada a un método o función con `as` de retorno, resuelta sin heurística.
- **Compatibilidades:** las mismas de `T1` (`../Asistente-vfp/src/core/features/argumentTypes.ts`):
  - los numéricos son compatibles entre sí;
  - `Date` es compatible con `DateTime`;
  - `Character` es compatible con `String`, `Memo` y `Varchar`;
  - `.NULL.`, `Variant` y una variable sin `as` aceptan cualquier cosa;
  - una variable de clase acepta cualquier objeto.
- **Mensaje:** `Tipo incorrecto en la asignación: lcNombre es Character y recibe Numeric (Clase.Metodo).`
- **Rendimiento:** reutiliza el recorrido de `T1` sobre las mismas líneas lógicas. Presupuesto de diagnósticos: ≤ 300 ms.
- **Tests:** literal incompatible → aviso; retorno incompatible de un método tipado → aviso; numéricos entre sí
  → nada; llamada heurística → nada.

### P3.7 Test de consistencia
- Un test verifica que el registro, el esquema de `zoo.diagnostics.rules` en `package.json` y la tabla de
  diagnósticos del README tengan los mismos códigos y las mismas severidades por defecto. Agregar una regla sin
  documentarla rompe el test.

## Criterios de aceptación
- Tests de cada requerimiento. `npm test` y `npm run typecheck` en verde en los dos repos, sin regresiones.
- README: tabla única de diagnósticos con código, severidad por defecto, regla y ancla (el destino de
  `codeDescription.href`); sección de configuración con `zoo.diagnostics.rules`, la supresión y los settings
  obsoletos.

## Validación manual (Organic.Dragonfish)
- Con `"zoo.diagnostics.rules": { "T1": "off" }`, desaparecen los avisos de tipos de argumento.
- `* zoo-disable-next-line L1` sobre una asignación suprime solo ese aviso.
- Una llamada a un método `[Obsoleto]` aparece tachada; una local sin uso, atenuada.
- **Analizar workspace** llena el panel de problemas, y **Limpiar** lo vacía.
- Clic en el código de un diagnóstico abre su fila en el README.

## Riesgos y notas
- **Migración de settings:** los alias evitan que alguien pierda su configuración al actualizar. Se quitan en la
  versión siguiente a esta, con aviso en el README.
- **`L2` en código existente:** al ser `hint`, solo atenúa el nombre, sin entrada visible en el panel de problemas.
