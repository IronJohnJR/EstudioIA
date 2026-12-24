# Fase 2 (versión 0.3.1): herencia

Repos: `Asistente-vfp-zoo` y el núcleo `../Asistente-vfp`. Requiere la fase 1 (0.3.0) cerrada. Índice:
[plan.md](plan.md). Origen: V3 de [temas-version-siguiente.md](temas-version-siguiente.md).

## Objetivo
Ayudar a escribir código que hereda: sugerir los métodos que se pueden sobrescribir, completar `dodefault()` con
los argumentos correctos y avisar de los errores típicos en los métodos sobrescritos y en las variables.

## Decisiones tomadas
- **Overrides:** se sugieren los métodos de toda la cadena de herencia, **incluidos los padres VCX y los stubs**
  (métodos de `.app` sin fuente), con el **padre directo primero**.
- **`dodefault(`:** se insertan los parámetros de la hija, **recortados a la cantidad que recibe el padre**. Si el
  padre recibe más, se insertan todos los de la hija: es válido en VFP, porque los que faltan llegan como `.F.`.
- **Más argumentos que parámetros:** el aviso entra en esta versión, **acotado a `dodefault()`**. Pasar de más da
  error en tiempo de ejecución.
- **Variable no declarada:** se avisa en **cualquier asignación**, no solo desde `dodefault()`. Severidad
  `information` y setting propio. La supresión por comentario llega en la 0.4.1 (P3.3).
- **Códigos nuevos**, ya con el estilo corto de la 0.4.1: `A1` (más argumentos que parámetros) y `L1` (variable no
  declarada).

## Requerimientos

### P2.1 Completar overrides al escribir `function` / `procedure`
- **Dónde:** dentro de una clase, en el mismo punto que las plantillas Organic (`templateCompletion` en
  `src/zoo/features/completion.ts`). Se aplican las mismas condiciones: palabra sola en la línea y nunca en
  strings, comentarios, `TEXT` o `#if .f.`.
- **Qué ofrece:** al escribir `function`, `procedure`, `protected function` o `hidden function`, además de las
  plantillas, un ítem por cada método de los ancestros que la clase **todavía no sobrescribe**:
  - la fuente es `index.ancestors(clase)` (`../Asistente-vfp/src/core/index/symbolIndex.ts`), con los miembros
    de cada ancestro (PRG, VCX y stubs);
  - se excluyen los `hidden` de los ancestros (no se pueden sobrescribir desde la hija) y los que ya define la
    clase;
  - un método que aparece en varios ancestros se ofrece una sola vez, tomado del más cercano.
- **Orden:** padre directo primero, después el abuelo, y así hacia arriba; dentro de cada clase, alfabético. Las
  plantillas Organic quedan después de los overrides. `sortText` con el nivel: `1_<nivel>_<nombre>`.
- **Etiqueta y detalle:** `Metodo( tcA, tnB ) as Tipo`, con el detalle `override de Padre` (y la capa si no es
  T1: `Organic.Core.app · VCX`). La documentación muestra el `NOTE` del padre.
- **Al aceptar**, se inserta con la indentación de la clase y el separador `*---…`, igual que la plantilla de
  método:
  ```foxpro
  	*-----------------------------------------------------------------------------------------
  	function Metodo( tcA as String, tnB as Number ) as Boolean
  		local llRetorno
  		llRetorno = dodefault( tcA, tnB )
  		$0
  		return llRetorno
  	endfunc
  ```
  - se conservan el modificador (`protected`), los nombres y los `as` de los parámetros del padre, y el `as` del
    retorno;
  - sin retorno (`as Void` o sin `as`), el cuerpo es `dodefault( … )` y `$0`;
  - el `dodefault(...)` va como placeholder del snippet, para poder borrarlo con una tecla;
  - sin `NOTE`: la documentación se hereda (el hover ya la muestra).
- **Rendimiento:** la cadena de ancestros ya está en memoria. Presupuesto de completion: ≤ 100 ms.

### P2.2 Argumentos de `dodefault(`
- **Dónde:** al escribir `dodefault(` dentro de un método de una clase cuyo padre define ese método (la
  resolución es la de `resolveCall` en `../Asistente-vfp/src/core/features/resolve.ts`).
- **Qué ofrece:** como **primer ítem** de completion, preseleccionado, los parámetros de la hija recortados a la
  cantidad del padre: `tcA, tnB`. Si la hija no tiene parámetros o el padre no recibe ninguno, no se ofrece nada.
- **Ayuda de parámetros:** sigue mostrando la firma del padre, como ya lo hace.
- **Tests:**
  - hija `(tcA, tnB)` y padre `(tcX, tnY)` → `tcA, tnB`;
  - hija `(tcA, tnB, tlC)` y padre `(tcX)` → `tcA`;
  - hija `(tcA)` y padre `(tcX, tnY)` → `tcA`;
  - fuera de un método sobrescrito → no se ofrece.

### P2.3 Aviso `A1`: más argumentos que parámetros en `dodefault()`
- **Regla:** `dodefault( a, b, c )` con más argumentos que los parámetros del método del padre.
- **Severidad:** `warning`. Mensaje: `Más argumentos que parámetros: Padre.Metodo recibe 2 y se le pasan 3.`
- **Setting:** `zoo.diagnostics.dodefaultArguments` (por defecto `true`). En la 0.4.1 pasa al registro de reglas.
- **No avisa:**
  - si se pasan menos argumentos (es válido);
  - si el padre no se resuelve o se resuelve solo por heurística;
  - si los argumentos usan macros (`&`).
- **Dónde:** junto a `argumentTypeDiagnostics` (`../Asistente-vfp/src/core/features/argumentTypes.ts`), que ya
  recorre las llamadas resueltas.
- **Tests:** 3 contra 2 avisa; 1 contra 2 no avisa; padre no resuelto no avisa.

### P2.4 Aviso `L1`: variable no declarada
- **Regla:** una asignación a una variable que no está declarada en el método. Se considera asignación:
  - `x = …`;
  - `store … to x, y`;
  - la variable de control de `for x = …`.
- **Está declarada** si aparece en el mismo método en:
  - `local`, `lparameters` o `parameters`;
  - `private` o `public`;
  - `dimension` o `declare`;
  - una firma `function F( x )`.
- **No se analiza** (para evitar falsos positivos):
  - propiedades: `this.x`, `thisform.x`, `.x` dentro de `with` y `objeto.x`;
  - asignaciones con macro (`&lcVar = …`) y métodos que usan `&` sobre nombres de variables;
  - código fuera de un `function` / `procedure` (programa principal de un `.prg`);
  - `Organic.Generated` y `Organic.Mocks`.
- **`private` heredado de quien llama:** una variable puede venir de un `private` declarado en el método que
  llama, y eso no se puede saber con certeza.
  > **Criterio propuesto, a confirmar al revisar esta spec:** avisar solo cuando el nombre tiene prefijo húngaro
  > de **local** (`l` + letra de tipo: `lc`, `ln`, `ll`, `lo`, `ld`, `lt`, `la`, `lu`…) o de **parámetro**
  > (`t…`). Los nombres con prefijo `p` (private) o `g` (global/public), o sin prefijo húngaro, no se analizan.
  > Así la regla sigue la convención del equipo y casi no da falsos positivos.
- **Severidad:** `information`. Mensaje: `Variable no declarada: lnResultado no está en local, lparameters ni parameters del método.`
- **Setting:** `zoo.diagnostics.undeclaredVariables` (por defecto `true`). En la 0.4.1 pasa al registro de reglas
  y gana la supresión por comentario.
- **Quick fix:** "Agregar `lnResultado` a `local`". Agrega el nombre a la primera línea `local` del método o, si no
  hay, crea una línea `local lnResultado` después de `lparameters` (o al principio del cuerpo).
- **Rendimiento:** usa el parseo del documento (locales y líneas lógicas). Presupuesto de diagnósticos: ≤ 300 ms en
  el archivo más pesado, medido con `zoo.trace`.
- **Tests:**
  - `lnX = dodefault()` sin `local` avisa, y el quick fix agrega `lnX` al `local` existente;
  - `store 0 to lnA, lnB` sin declarar avisa por los dos;
  - `for lnI = 1 to 10` sin declarar avisa;
  - `this.nX = 1`, `.nX = 1` en `with` y `pcX = 1` no avisan;
  - una variable declarada en `private` o `public` del mismo método no avisa.

### P2.5 Mensajes de diagnóstico con formato parejo
- **Formato:** una sola oración que empieza por el problema, seguida de dos puntos y el detalle, terminada en
  punto: `<Problema>: <detalle>.` Los símbolos van como `Clase.Metodo` y los literales entre comillas. El código
  no va en el mensaje (VS Code lo muestra aparte).
- **Revisar** los mensajes actuales de `src/zoo/diagnostics/zooDiagnostics.ts`, de `D1`/`D2` en el núcleo
  (`prgParser.ts`, `noteParser.ts`) y de `argTypeMismatch`. Los que más se apartan son:
  - `N0`: `X está marcado como [Obsoleto].` → `Obsoleto: X está marcado como [Obsoleto] en su NOTE.`;
  - `N4`: tiene dos oraciones;
  - `N6`;
  - `D3`, que es muy largo: el detalle va a `relatedInformation`, que ya lo tiene.
- **Tests:** se actualizan los que comparan mensajes. Ningún código ni severidad cambia en este paso.

## Criterios de aceptación
- Tests de cada requerimiento en `test/zoo.test.ts`, con fixtures de clases con padre en otro repo, padre VCX y padre
  en stub.
- `npm test` y `npm run typecheck` en verde en los dos repos, sin regresiones de la fase 1.
- README: filas nuevas en la tabla de funcionalidades (overrides, `dodefault`) y en la de diagnósticos (`A1`, `L1`),
  y los dos settings nuevos.

## Validación manual (Organic.Dragonfish)
- En una entidad (`define class ent_x as din_entidadx of din_entidadx.prg`), escribir `function` → aparecen los
  métodos de `Din_EntidadX` y de sus ancestros, el padre directo primero.
- Elegir uno con parámetros y retorno → se inserta la firma completa con `dodefault`.
- Escribir `dodefault(` dentro de un override → el primer ítem son los parámetros.
- `lnX = 1` sin `local` → aviso `L1` y el quick fix lo agrega.

## Riesgos y notas
- **Ruido de `L1` en código existente:** es `information`, así que no ensucia como un warning. Si igual molesta, se
  apaga con su setting hasta la 0.4.1.
- **Padres VCX:** la firma de un método VCX sale del lector de VCX (`src/zoo/vcx/`). Si un método VCX no tiene
  `lparameters` legible, se inserta sin parámetros.
