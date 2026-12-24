# Extensión VS Code para Visual FoxPro Organic: navegación semántica y ayuda contextual

> **Estado:** análisis y especificación (2026-11-11). Todavía no hay implementación.
> **Destino:** este documento se escribe como especificación ejecutable por un agente IA. Las secciones 1 a 5 son el análisis; la 6 es el diseño; la 7 es el plan con criterios de aceptación.
> **Repositorio de implementación propuesto:** `ZooLogicSA.VCExtension` (extensión `zoo-tool-kit`). Conviene mover este archivo allí, a `docs/adr/`, cuando se apruebe.

---

## 1. Resumen y conclusión

**Se puede hacer, con precisión alta en el código del framework y precisión parcial en código dinámico.** Lo que se pide (ir a definición, a implementación, a referencias, y mostrar ayuda al pasar el mouse sobre clases, métodos y propiedades propias del framework Organic) se resuelve con un **Language Server (LSP) en TypeScript** dentro de `zoo-tool-kit`. Ese servidor tiene que entender cuatro cosas que el lenguaje VFP no expresa por sí solo:

1. **Las fábricas del runtime** (`InstanciarEntidad`, `InstanciarComponente`, `CrearObjetoPorProducto`, `CrearObjeto`, kontrolers, listados, etc.). Son nombres de clase dentro de strings, y se resuelven con reglas de prefijos y de producto. Esas reglas son deterministas y se pueden codificar (sección 3).
2. **El producto activo** (`cProyecto`: `ColoryTalle`, `FELINO`, `ZL` o vacío). Cambia qué clase se instancia.
3. **La solución multi-repo desacoplada.** Desde Feline no hay fuentes de Core ni de Drawing, solo `.app` + `.symbols` + stubs generados por dovfp. El índice tiene que combinar fuentes con distinta calidad de información (sección 4).
4. **La documentación con `NOTE`** como docstring. Ya existe una convención en propuesta (sección 5).

Además de navegar, la extensión **ayuda al escribir**: al abrir `(` muestra los parámetros del método con su descripción del `NOTE`, resaltando el actual a medida que se escriben las comas; después de `.` sugiere los miembros de la clase, y dentro de los literales de fábrica sugiere los nombres válidos. La ayuda de parámetros está desde la Fase 1. La completion general de identificadores queda afuera a propósito, porque ya la cubren VS Code y los asistentes IA (sección 6.10).

Hay que aceptar desde el principio un límite: VFP es dinámico (macros `&`, `EVALUATE`, nombres de clase armados por concatenación, `TYPE()`). Para esos casos la extensión no adivina: muestra los candidatos por nombre, ordenados por probabilidad, y lo marca como "resolución heurística".

**Dos cambios chicos en dovfp multiplican el valor** de la extensión: agregar número de línea y docstring (`NOTE`) al archivo `.symbols`, y copiar el `NOTE` a los stubs. Con eso, la ayuda y la navegación funcionan desde Feline sobre clases de Core aunque no estén sus fuentes (sección 6.6).

---

## 2. Lo que ya existe (punto de partida)

| Pieza | Ruta | Qué aporta | Qué le falta |
|---|---|---|---|
| **zoo-tool-kit** (extensión oficial) | `c:\LinceV3\ZooLogicSA.VCExtension` | Id de lenguaje `foxpro` para `.prg`, gramática TextMate `source.foxpro`, Outline (`src/services/vfpOutline/vfpParser.js`, `vfpSymbolProvider.js`), lector de `.symbols` (`appSymbolsParser.js`), visor de APP/EXE, Test Controller sobre dovfp (`src-ts/testing`) | No tiene providers de Definition, References, Hover ni Implementation. **`appSymbolsParser.js` descarta las líneas que no tienen 5 columnas, y el formato actual v2.5 tiene 8, así que hoy no lee nada útil.** |
| **vsc-f12-vfp** (instalada) | `%USERPROFILE%\.vscode\extensions\zoo-logic.vsc-f12-vfp-1.0.4` | Go-to-definition por regex: herencia `AS X OF y.prg`, `THIS.metodo()`, búsqueda en la clase padre | Registra sus providers para el lenguaje `vfp`, pero `.prg` está asociado a `foxpro`, así que solo funciona por la keybinding F12. No tiene índice ni soporte de VCX. Sirve como referencia de lógica, no como base. |
| **dovfp `.symbols`** | `<proyecto>\Organic.BusinessLogic\bin\<App\|Exe\|Test>\<Proyecto>.symbols`, copiado a `packages\App\` de quien lo referencia | Índice por proyecto de CLASS / METHOD / PROPERTY / PROCEDURE, con clase padre, tipo de archivo, ruta relativa del fuente, tipo de retorno y firma. Formato texto separado por `\|` (v2.5). | **No tiene número de línea ni docstring.** De los VCX solo trae las clases. No incluye las clases `Din_*` generadas. |
| **dovfp stubs** | `obj\<tipo>\_dovfp_stubs\<Proyecto>\<clase>.prg` | Un PRG por clase de cada `.app` referenciado, con la herencia y los métodos vacíos (firmas) | Son artefactos de build: pierden la librería del padre y no tienen comentarios. |
| **dovfp `VfpCodeParser`** | `ZooLogicSA.dovfp\dovfp.Core\Services\CodeParsing\VfpCodeParser.cs` | Parser heurístico línea por línea: clases, métodos, propiedades, tags `*-- @tag:` | No maneja continuación `;`. No se publica como paquete. Se usa como referencia para portar, no como dependencia. |
| **mcp.server** | `c:\LinceV3\mcp.server` | Repo vacío con la intención de "soporte IA en VS Code sobre Organic" | Podría reutilizar el índice de esta extensión (sección 6.8). |

No existe hoy ningún LSP, AST ni índice con posiciones para VFP en el ecosistema.

---

## 3. Cómo resuelve clases el runtime Organic (hallazgos verificados)

Todo sale de `c:\LinceV3\Organic.Core\Organic.BusinessLogic\CENTRALSS\Nucleo\_Base\zoo.prg` y `zoosession.prg`. `P` es `_screen.zoo.app.cProyecto`.

### 3.1 Producto activo (`cProyecto`)

| Solución | Clase aplicación | `cProyecto` |
|---|---|---|
| Core / Drawing / Generator | `aplicacionbase.prg:53` | `""` |
| Feline | `Felino\_base\aplicacionfelino.prg:11` | `"FELINO"` |
| Dragonfish | `ColorYTalle\_Base\aplicacioncolorytalle.prg:9` (hereda de `AplicacionFelino`) | `"ColoryTalle"` |
| ZL | `Zl\AplicacionZL.prg:50` | `"ZL"` |

Las comparaciones no distinguen mayúsculas.

### 3.2 Fábricas y precedencia

| Fábrica | Código | Orden de búsqueda (gana el primero que existe) |
|---|---|---|
| `InstanciarEntidad(X)` | `zoo.prg:176`, `ObtenerNombreEntidadV2:288` | `Ent<P>_X` (sin `_` entre `Ent` y `P`: `EntColoryTalle_Cliente`) → `Ent_X` → `Din_EntidadX` |
| `InstanciarComponente(X)` | `zoo.prg:208`, `ObtenerNombreComponente:264` | `<P>_X` → `X` → `Din_X`. `X` ya incluye "Componente" (`ComponenteCajero`). Después llama a `.Inicializar()`. |
| `CrearObjetoPorProducto(C[,lib])` | `zoo.prg:231-261` | `<P>_C` (archivo `<P>_lib`) → `C` (archivo `lib`, por defecto `C.prg`). **Hay un solo nivel de producto.** |
| `CrearObjeto(C[,lib])` (`_screen.zoo`, `this`, `app`) | `zoosession.prg:116` | Sin producto. Archivo = `lib` o `C.fxp`. Si `C` tiene un punto, es una clase .NET (sin destino navegable). |
| `NuevoObjeto(cont, nombre, C, lib)` | `zoo.prg:357-452` | Igual que `CrearObjeto`. |
| `ObtenerHerenciaDeNombre("A,B,C", X, S)` | `zoo.prg:152` | `A+X+S` → `B+X+S` → `C+X+S` |
| Kontroler (lo resuelve el generador) | Drawing `interpretemetadataedicion.prg:70-92` | `Kontroler<P>_X` → `KontrolerX` → `Din_KontrolerX` |
| Listados | `Nucleo\listados\factorydelistados.PRG:40` | `Per_…` → `Lis_<P>ListadoN` → `Lis_ListadoN` → `Din_ListadoN` (+ tipo) |
| Transferencias | `Nucleo\transferencias\managertransferencias.PRG:89` | `Trans_<P>transferencia` → `Trans_transferencia` → `din_transferencia` (+ X + `Objeto`) |
| REST | `Nucleo\API\EjecutorServicioRest.PRG:53` | `Ent<P>_X_REST` → `Ent_X_REST` → `Din_EntidadX_REST` |
| Servicios con producto como sufijo | `aplicacionbase.prg`, `zoo.prg:134` | `Modulos<P>` → `Modulos`, `ServiciosAplicacion<P>` → `ServiciosAplicacion`, etc. |
| Proxies | `ColoryTalle_ZooConstructor.PRG` | `X` → `XPROXY` (subclase vacía). Para navegar se ignora: se salta a `X`. |

Además, `BuscarClase` (`zoosession.prg:47`) consulta la caché, después el mapa de `.symbols` (`InstanceFactory.MapaClasesSymbols`, con prioridad **Core > Drawing > Generator > AdnImplant > Feline > vertical**, y PRG antes que VCX) y por último el `SET PATH`.

### 3.3 Correcciones al planteo inicial (importante para el diseño)

- **`CrearObjetoPorProducto` no recorre una cadena `colorytalle_X → felino_X → X`.** Prueba solamente `<P>_X` y, si no existe, `X`. La "cadena" que se ve (`ColorYTalle_ColaboradorListaDinamica → Felino_ColaboradorListaDinamica → ColaboradorListaDinamica`) es **herencia de clases** (`DEFINE CLASS … AS Padre OF Padre.prg`), no búsqueda de la fábrica. Para la extensión son dos ejes distintos:
  - *Resolución* (qué clase concreta crea la fábrica en el producto P).
  - *Jerarquía* (de quién hereda esa clase, posiblemente en otro repo).
- **`colorytalle_colaboradorCheques` hoy no se alcanza por fábrica.** Existe (`ColorYTalle\Ventas\colorytalle_colaboradorCheques.PRG:1`, `AS colaboradorCheques`), pero todos los puntos de creación usan `CrearObjeto( "ColaboradorCheques" … )` sin producto. Por ejemplo, `entcolorytalle_comprobantedecaja.PRG:121` en Dragonfish, y `componentecaja.prg:1440` y `componentecheques.PRG:63` en Feline. **Es un posible bug fuera del alcance de este documento**, y es justo el tipo de cosa que la extensión debería detectar (diagnóstico D3, sección 6.7).

### 3.4 Jerarquías reales que hay que navegar

```
ComboListaDinamica (Drawing)  ──CrearObjetoPorProducto("ColaboradorListaDinamica")──▶ resuelve según P
ColaboradorListaDinamica      (Drawing  Dibujante\_Base)        AS ZooSession
 └─ Felino_ColaboradorListaDinamica      (Feline   Felino\_base)       AS ColaboradorListaDinamica
     ├─ ColorYTalle_ColaboradorListaDinamica (Dragonfish ColorYTalle\_Base)
     └─ ZL_ColaboradorListaDinamica          (ZL        Zl\_Base)

EntColoryTalle_Cliente (Dragonfish) AS Ent_cliente (Feline) AS Din_EntidadCliente (Feline Generated) AS entidad (Core) AS TipoBase AS ZooSession
Ent_Valor (Feline)  AS Din_EntidadValor (Feline Generated)  AS entidad (Core)
ComponenteCajero (Feline) AS Din_ComponenteCajero (Feline Generated) AS Componente (Core)
```

Los productos extienden al padre por override con `dodefault()`. Por ejemplo, `ObtenerConcepto` y `ObtenerColeccionConcepto` en cada `*_ColaboradorListaDinamica` terminan en `otherwise … dodefault(...)`. Por eso "ir a implementación" sobre un método base tiene que listar los overrides de todos los repos visibles.

Cuando el padre está en otro `.app`, antes del `define` se agrega una línea: `_screen._instanceFactory.LoadReference("AplicacionFelino", "Organic.Feline.app")` (`aplicacioncolorytalle.prg:3`). Esa línea es una pista explícita del repo de origen.

### 3.5 Fuentes de tipo para inferir objetos

- `goServicios.<Prop>`: tabla de métodos `<Prop>_Access()` en Core `Nucleo\_Base\serviciosaplicacion.PRG` (líneas ~241, 415-428), que usan `CrearObjetoServicios("<Clase>")` (y este, `CrearObjetoPorProducto`). Por ejemplo, `Mensajes` → `<P>_Mensajes` o `Mensajes`, `Errores` → `ManagerErrores`, `Entidades` → `ManagerEntidades`.
- Globales `go*`: `aplicacionbase.prg:1752-1776` (`IniciarServicio(clase, prop, global)`). Por ejemplo, `goFormularios` → `ManagerFormularios`, `goDatos` → `ServicioDatos`, `goParametros` → `din_parametros`.
- `_screen.zoo` → `Zoo`; `_screen.zoo.app` → `Aplicacion<P>`.
- Anotaciones en el código:
  - `#if .f. / local this as X of X.prg / #endif` dentro de las clases (369 archivos en Feline).
  - Unas 3.800 apariciones de `LOCAL x as Clase of Lib.prg`, de parámetros con `as`, y de retornos `function oX_Access() as Clase of Lib.prg`.
  - También hay variantes con errores tipográficos (`as X as X.prg`) que el parser debe tolerar.

### 3.6 Volumen (dimensiona el diseño del índice)

| Repo | PRG negocio | VCX | PRG generados | Tamaño `Organic.Generated` |
|---|---|---|---|---|
| Core | 467 | 82 | 2.007 | 129 MB |
| Drawing | 827 | 21 | 3.154 | 334 MB |
| Feline | 1.221 | 28 | 12.977 | 2,5 GB |
| Dragonfish | 529 | 2 | 8.138 | 2,1 GB |
| ZL | 661 | 4 | 18.618 | 1,8 GB |

**Consecuencia:** el código generado **no se puede indexar completo** con un parseo del contenido. Hay que indexarlo **por nombre de archivo** (convención: clase = nombre del archivo, `Din_EntidadValor.prg`) y parsear bajo demanda, o hacer un escaneo liviano solo de las líneas `define class` y `function`/`procedure`.

---

## 4. Problema multi-repo: qué se ve desde cada solución

Las soluciones solo se referencian por `AppReference` a los `.app` compilados (`Organic.Dragonfish.vfpproj:117-123`: AdnImplant, Core, Drawing, Generator, Feline). Hay dos modos:
- **NuGet:** los `.app` y `.symbols` en `packages\App\`.
- **Local:** rutas a `..\..\Organic.X\Organic.BusinessLogic\bin\App\` vía `convert-to-local-appreferences.ps1`.

La extensión tiene que construir, para cada workspace, una **pila de capas** con fuentes de información de distinta calidad:

| Nivel | Fuente | Ubicación | Da posición exacta | Da documentación | Da miembros |
|---|---|---|---|---|---|
| **T1** | Fuentes del workspace actual | `Organic.BusinessLogic`, `Organic.Hooks`, `Organic.Generated` | Sí | Sí (`NOTE`) | Sí |
| **T2** | Fuentes de repos hermanos (si están clonados) | `c:\LinceV3\Organic.Core`, etc. (configurable) | Sí | Sí | Sí |
| **T3** | `.symbols` de los `.app` referenciados | `packages\App\*.symbols` o `..\Organic.X\…\bin\App\*.symbols` | Hoy no (solo archivo); sí con v2.6 | Hoy no; sí con v2.6 | Sí (PRG); solo clases (VCX) |
| **T4** | Stubs de dovfp | `obj\*\_dovfp_stubs\<Proyecto>\*.prg` | Sí, pero en el stub | Hoy no; sí con el cambio 6.6 | Sí (firmas) |

**Regla de resolución:** para cada símbolo se usa el nivel más alto disponible, y en el hover se indica la procedencia (por ejemplo, "Organic.Core.app · símbolos v2.5 · sin fuente local"). Si el destino es T3 sin línea, "Go to Definition" abre el archivo fuente de T2 cuando existe la ruta, o el stub T4 en la línea del método.

**Repos "aguas abajo":** desde Drawing no se ve Feline (Feline depende de Drawing y no al revés). Pero "ir a implementación" sobre `ColaboradorListaDinamica.ObtenerConcepto` es más útil si muestra los overrides de Feline, Dragonfish y ZL. Para eso hay una configuración opcional `organic.downstreamRoots`: esos repos se incluyen solo para Implementation, References y TypeHierarchy, marcados como "consumidor", y nunca para resolver tipos.

---

## 5. `NOTE` como docstring

### 5.1 Estado actual

- Se usa solo en `Organic.Drawing\…\Dibujante\_Base\ComboListaDinamica.prg` (líneas 25, 48, 70 y 153).
- La convención está definida en `Organic.Drawing\.claude\agents\developer.md`, líneas 410-458, como **propuesta en validación con el equipo, todavía no es regla**. El registro de la decisión está en `c:\LinceV3\ComboListaDinamica\ObtenerListaInyeccionYNote.md` §3.4.
- `*--` no sirve como alternativa: los tests ya usan `*-- @tag:` como metadato que lee dovfp, y tiene que ir en la línea inmediatamente anterior a la función. Por eso `NOTE` va antes de esas etiquetas.

Ejemplo real (`ComboListaDinamica.prg:47-54`):

```foxpro
	*-----------------------------------------------------------------------------------------
	NOTE	[Generacion] Devuelve las opciones del combo listas para asignar a RowSource. ;
			Lo llama el formulario generado (ver DespuesDeSerializar). ;
			Parametros: ;
				tcEntidad - Entidad del combo (con o sin el prefijo ADT_). ;
				tcAtributo - Atributo de la entidad. ;
			Retorna: String - etiqueta,valor,... sin coma final; "" si la clave no tiene definicion.
	function ObtenerLista( tcEntidad as String, tcAtributo as String ) as String
```

### 5.2 Gramática formal que debe implementar la extensión

```
DocBlock      := NoteLine ( ContLine )*            ; líneas físicas unidas por ';' final
NoteLine      := WS* ("NOTE"|"note") (TAB|SP)+ Body
Body          := [ "[" Categoria "]" ] Resumen ( Detalle )* [ Parametros ] [ Retorna ] [ Ejemplo ]
Categoria     := "Dependencia" | "Extension" | "Generacion" | "Contrato" | "Gotcha" | Identificador
Parametros    := "Parametros:" ( Param )+          ; también "Parámetros:"
Param         := Identificador WS* "-" WS* Texto
Retorna       := "Retorna:" WS* Tipo WS* "-" WS* Texto
Ejemplo       := "Ejemplo:" ( Texto )+             ; PROPUESTA nueva (sección 5.4)
```

- **Asociación:** un `DocBlock` documenta la **primera declaración que lo sigue** (`function`, `procedure`, `define class`, o una declaración de propiedad dentro de la clase). Entre los dos solo puede haber líneas en blanco, separadores `*---…` o etiquetas `*-- @…`. Si aparece cualquier otra sentencia, el bloque queda huérfano (diagnóstico D1).
- **Texto:** se quita el `;` de continuación y la indentación, se respetan los saltos lógicos y se colapsan los espacios. Al mostrarlo se convierte a Markdown: la categoría como *badge* en negrita, los parámetros como lista y el retorno en una línea propia.
- **Respaldo cuando no hay `NOTE`:** se usan los comentarios `*!*`, `*` o `&&` contiguos inmediatamente encima de la declaración, excluyendo separadores y `@tags`, y en la clase el `&&` que sigue al bloque `#if .f.`. Se muestran marcados como "comentario (no docstring)".
- **Encoding:** los `.prg` se leen como **Windows-1252** (`iconv-lite`). Nunca como UTF-8.

### 5.3 Trampa del lenguaje que la extensión debe detectar

Si la **última** línea del `NOTE` termina en `;`, VFP toma la línea siguiente (la `function`) como parte del comentario y **el método desaparece en silencio** (`developer.md:456`). Esto es el diagnóstico D2 (error) y tiene que tener *quick fix*.

### 5.4 Propuestas de mejora a la convención (a validar con el equipo)

1. Agregar una sección opcional `Ejemplo:` para métodos públicos de framework.
2. Permitir `NOTE` antes de una declaración de propiedad (`nCantidad = 0`) y antes de `define class`, para documentar clases.
3. Agregar la categoría `[Obsoleto]`, que la extensión mostraría tachado (como `@deprecated`).
4. Un snippet `note` en `zoo-tool-kit` que genere el esqueleto a partir de la firma.

---

## 6. Diseño de la solución

### 6.1 Arquitectura

```
┌──────────────── VS Code ─────────────────┐
│ zoo-tool-kit (cliente, ext host)          │
│  • activa con language "foxpro"           │
│  • LanguageClient ──── IPC ───────────┐   │
└───────────────────────────────────────┼───┘
                                        ▼
┌──────────── organic-vfp-language-server (Node, TS) ────────────┐
│ Workspace model ── capas T1..T4, producto P, orden de .app     │
│ Lexer/Parser PRG tolerante ── AST liviano por archivo          │
│ VCX/SCX reader (DBF+FPT en Node)        [fase 5]               │
│ SymbolIndex (clases, miembros, herencia, docs, refs)           │
│ FactoryResolver (reglas JSON de la sección 3.2)                │
│ TypeInference (this, locals AS, props AS, go*, factorías)      │
│ Providers LSP: definition, implementation, references, hover,  │
│   typeHierarchy, documentSymbol, workspaceSymbol, codeLens,    │
│   signatureHelp, completion, diagnostics                       │
│ Cache persistente (workspaceStorage) + file watcher            │
└────────────────────────────────────────────────────────────────┘
```

**Por qué LSP y no providers sueltos en el extension host:** indexar decenas de miles de archivos no debe bloquear la UI; el modelo de cancelación y progreso ya viene resuelto; y el mismo servidor se puede exponer después por MCP para agentes IA (sección 6.8) o usar desde otros editores.

**Tecnología:** TypeScript, `vscode-languageserver` / `vscode-languageclient`, `iconv-lite` (1252), `fast-glob`, y un lector DBF/FPT propio o `dbffile` para la fase 5. El código va en `src-ts/language/` (cliente) y `server/` (servidor) dentro de `ZooLogicSA.VCExtension`, compilado con el `tsconfig` existente.

### 6.2 Modelo de workspace

Al iniciar, para cada carpeta del workspace:

1. **Detectar la solución:** buscar `*.vfpsln` y el `.vfpproj` de `Organic.BusinessLogic`.
2. **Producto P:**
   - Configuración `organic.producto` si está definida.
   - Si no, el valor del regex `cProyecto\s*=\s*["'](\w+)["']` en la clase `Aplicacion*` del propio repo.
   - Si no, `""`.
   - Valores esperados: Dragonfish = `ColoryTalle`, Feline = `FELINO`, ZL = `ZL`.
3. **Capas:** leer los `AppReference` del `.vfpproj` en orden. Para cada `Organic.X.app`, ubicar:
   - (a) la fuente hermana: `organic.sourceRoots`, por defecto `${workspaceFolder}/../Organic.X`;
   - (b) el `.symbols`: la ruta local que dejó `convert-to-local-appreferences.ps1`, o `packages\App\Organic.X.symbols`;
   - (c) los stubs en `obj\*\_dovfp_stubs\Organic.X\`.
4. **Prioridad de duplicados:** Core > Drawing > Generator > AdnImplant > Feline > vertical, y PRG > VCX. Es el mismo orden que `MapaClasesSymbols`.
5. **Repos aguas abajo** (opcional): `organic.downstreamRoots`.

Configuración (`contributes.configuration`):

```jsonc
{
  "organic.producto": "",                       // override de cProyecto
  "organic.sourceRoots": { "Organic.Core": "../Organic.Core" },  // fuentes hermanas
  "organic.downstreamRoots": ["../Organic.Dragonfish", "../Organic.ZL"],
  "organic.indexGenerated": "headers",          // "none" | "headers" | "full"
  "organic.factories": [ /* reglas extra o sobrescritas, ver 6.4 */ ],
  "organic.docstring.fallbackComments": true
}
```

### 6.3 Parser PRG

Es tolerante a errores, trabaja por **líneas lógicas** (une las continuaciones `;`) y devuelve un AST liviano con rangos.

Reconoce:
- `DEFINE CLASS n AS p [OF lib] [OLEPUBLIC]` … `ENDDEFINE`.
- `[PROTECTED|HIDDEN] FUNCTION|PROCEDURE n( params ) [AS T [OF lib]]`, `LPARAMETERS`, `PARAMETERS`.
- Propiedades a nivel de clase:
  - asignaciones `x = …`;
  - `DIMENSION`;
  - listas `PROTECTED a, b` y `HIDDEN a, b`;
  - `ADD OBJECT n AS c`;
  - pares `x_Access` / `x_Assign`.
- Tipos:
  - `LOCAL a as T of L, b as T`;
  - `#IF .F. … local this as X of X.prg … #ENDIF`;
  - la variante con error tipográfico `as X as X.prg`.
- Comentarios: `*`, `&&`, `NOTE`, `REM` y `*-- @tag:` (los tags se conservan).
- Bloques que no son código y hay que saltear: `TEXT … ENDTEXT`, y strings con `"…"`, `'…'` y `[…]` (ojo: `[` también se usa como subíndice de arreglo; se decide por contexto).
- `LoadReference("Clase", "Organic.X.app")` como pista de capa.
- **Llamadas a fábricas** con argumentos literales (se registran como "referencias de string" a clases).
- Llamadas `obj.metodo(` y `dodefault(`, y accesos `obj.prop` (para referencias).

Se puede usar como referencia `VfpCodeParser.cs` de dovfp y `vfpParser.js` de zoo-tool-kit, pero el parser nuevo reemplaza al del Outline para que haya una sola fuente de verdad.

### 6.4 FactoryResolver

Las reglas se definen como **datos** (JSON embebido en la extensión y extensible por configuración), no en código, porque son reglas del framework que pueden cambiar en Core:

```jsonc
[
  { "method": "InstanciarEntidad",     "receiver": ["_screen.zoo", "zoo"], "arg": 0,
    "candidates": ["Ent{P}_{X}", "Ent_{X}", "Din_Entidad{X}"] },
  { "method": "InstanciarComponente",  "arg": 0, "candidates": ["{P}_{X}", "{X}", "Din_{X}"], "after": ["Inicializar"] },
  { "method": "CrearObjetoPorProducto","arg": 0, "libArg": 1, "candidates": ["{P}_{X}", "{X}"] },
  { "method": "CrearObjeto",           "arg": 0, "libArg": 1, "candidates": ["{X}"], "netIfDot": true },
  { "method": "NuevoObjeto",           "arg": 2, "libArg": 3, "candidates": ["{X}"] },
  { "method": "ObtenerHerenciaDeNombre","prefixListArg": 0, "arg": 1, "suffixArg": 2 },
  { "method": "CrearObjetoServicios",  "arg": 0, "candidates": ["{P}_{X}", "{X}"] }
]
```

Para cada llamada con argumento literal, el resolver devuelve:
- **`efectiva`:** el primer candidato que existe en el índice para el producto P.
- **`candidatas`:** todas las que existen, en orden de precedencia, cada una con su capa.
- **`porProducto`:** la resolución para cada producto conocido (`""`, `FELINO`, `ColoryTalle`, `ZL`). La usa el hover: "en ColorYTalle → `ColorYTalle_ColaboradorListaDinamica`; en Feline → `Felino_…`; en Core/Drawing → `ColaboradorListaDinamica`".

`{P}` vacío elimina el candidato que lo contiene (no genera `_X`).

Si el argumento **no es literal** (`"Din_Abm" + lcEntidad`, `&lcClase`), no hay resolución: se marca "dinámica" y, si existe un fragmento literal, se ofrece una búsqueda de clases que empiezan con ese prefijo.

### 6.5 Inferencia de tipos (mínima y suficiente)

Para resolver `a.b.Metodo` se evalúa de izquierda a derecha:

| Expresión | Tipo |
|---|---|
| `this` | clase contenedora |
| `thisform` | clase del form contenedor |
| `dodefault(…)` | mismo método en la clase padre (salto directo) |
| `_screen.zoo` | `Zoo` |
| `_screen.zoo.app` | `Aplicacion{P}` (resuelto como en 3.1) |
| `goServicios` | `ServiciosAplicacion{P}` → `ServiciosAplicacion` |
| `goServicios.<Prop>` | tabla extraída de los `<Prop>_Access()` de `serviciosaplicacion.PRG` + `FactoryResolver` |
| `goFormularios`, `goDatos`, … | tabla extraída de las llamadas `IniciarServicio(...)` en `aplicacionbase.prg` |
| `local lo as X of Y` / parámetro `as X` | `X` |
| `lo = <fábrica>("Lit")` (última asignación en el mismo procedimiento) | resolución efectiva |
| `this.oX` | en orden: `#if .f.`, `oX_Access() as X`, asignación `this.oX = <fábrica>(…)` o `createobject/newobject("X")` dentro de la clase |
| desconocido | sin tipo → **fallback por nombre** |

Las tablas de `goServicios` y `go*` **no se escriben a mano**: se extraen del código de Core (T2), o se toman de una tabla embebida generada en build cuando Core no está disponible.

**Fallback por nombre:** si no se puede inferir el tipo, "Go to Definition" sobre `.Metodo` devuelve todos los `Metodo` del índice. Se ordenan así: primero las clases de la jerarquía de `this`, después las clases referenciadas en el archivo, y al final el resto (máximo 50). El hover muestra "resolución heurística: N candidatos".

### 6.6 Cambios propuestos en dovfp (habilitan la navegación y la ayuda sin fuentes)

1. **`.symbols` v2.6** (`dovfp\Commands\Project\Services\SymbolsFileService.cs`): agregar columnas al final, para mantener compatibilidad hacia atrás.
   - `[9] LineNumber`: línea de la declaración en el fuente.
   - `[10] Doc`: texto del `NOTE` normalizado, con escapes `\|` → `\\|` y salto de línea → `\n`.
   - Los lectores existentes (`MapaClasesSymbols` en Core `InstanceFactory.prg`, `MockIndexService` de dovfp, `appSymbolsParser.js`) tienen que tolerar columnas extra. **Hay que verificar `MapaClasesSymbols.Cargar` (InstanceFactory.prg:274-387) antes de publicar.**
2. **Stubs con documentación:** al generar `_dovfp_stubs`, copiar el `NOTE` encima de cada método y la línea `* @source <ruta>:<línea>`. Así, aun sin `.symbols` v2.6, el stub navega y documenta.
3. *(Opcional)* Incluir las clases `Din_*` del `Organic.Generated` del proyecto en el `.symbols` del producto. Si no, desde Dragonfish no se ve `Din_EntidadValor` de Feline salvo con fuentes hermanas.

Mientras esto no exista, la extensión funciona con T1, T2 y T4, y hace un escaneo propio en lugar de T3.

### 6.7 Funcionalidades (requisitos)

| Id | Funcionalidad | Comportamiento esperado |
|---|---|---|
| **F1** | Go to Definition (F12) | Sobre un nombre de clase (en `AS`, `OF`, `createobject`, `newobject` o un literal de fábrica), un método, una propiedad, `dodefault` o un `go*`. Va a la declaración efectiva para P. Sobre un literal de fábrica con varias candidatas, devuelve varias ubicaciones en orden (*peek*). Sobre `OF lib.prg`, abre el archivo. |
| **F2** | Go to Implementation (Ctrl+F12) | Sobre una clase, lista sus subclases transitivas en todas las capas y en los repos aguas abajo. Sobre un método, lista los overrides en esas subclases. Ejemplo: `ColaboradorListaDinamica.ObtenerConcepto` → overrides en `Felino_`, `ColorYTalle_` y `ZL_`. |
| **F3** | Find References (Shift+F12) | Llamadas `x.Metodo(` cuyo receptor se infiere de la jerarquía, literales de fábrica que resuelven a la clase, `AS Clase`, `OF lib` y `DEFINE CLASS … AS Clase`. Las referencias heurísticas se agrupan aparte. Las que vienen de código generado van detrás de un filtro. |
| **F4** | Hover | Firma; docstring `NOTE` en Markdown; jerarquía resumida (`ColorYTalle_X → Felino_X → X → ZooSession`); procedencia (capa/app); para literales de fábrica, la tabla `porProducto`. Para un método heredado, se muestra el doc del ancestro más cercano que tenga `NOTE` ("heredado de X"). |
| **F5** | Type Hierarchy | `prepareTypeHierarchy`, `supertypes` y `subtypes` nativos de VS Code. |
| **F6** | Document Symbols / Outline + Workspace Symbols (Ctrl+T) | Reemplaza al Outline regex actual. Workspace Symbols busca en todas las capas. |
| **F7** | CodeLens (configurable) | Sobre una clase: "N subclases · resuelta por `CrearObjetoPorProducto` en: ColorYTalle, ZL". Sobre un método: "N overrides". |
| **F8** | Signature Help | Al abrir `(` muestra la firma con el tipo de cada parámetro y la descripción de `Parametros:` del `NOTE`. **El parámetro actual se resalta en negrita y avanza con cada `,`** (`activeParameter` de LSP). Si el método tiene overrides con firmas distintas, se muestran varias firmas. Detalle en 6.7.1. |
| **F9** | Completion de miembros | Después de `.`, cuando el tipo del receptor se conoce: métodos y propiedades de la jerarquía, con doc. Respeta `protected`/`hidden` fuera de la clase. **Al aceptar un método (Tab/Enter) se insertan los paréntesis y se abre F8** (6.7.1). |
| **F9b** | Completion de literales de fábrica | Con el cursor dentro del string literal de `InstanciarEntidad("…")`, `InstanciarComponente("…")`, `CrearObjetoPorProducto("…")` y el resto de las reglas de 6.4: ofrece los nombres que el `FactoryResolver` puede resolver, con la clase efectiva para P como detalle. Evita nombres mal escritos que hoy fallan recién en runtime (complementa D4). |
| **D1** | Diagnóstico: `NOTE` huérfano | Warning. |
| **D2** | Diagnóstico: `NOTE` cuya última línea termina en `;` y se come la declaración siguiente | Error + quick fix "quitar `;` final". |
| **D3** | Diagnóstico: clase de producto inalcanzable | Info. Una clase `{P}_X` existe, pero ninguna llamada usa `CrearObjetoPorProducto`/`InstanciarComponente`/`CrearObjetoServicios` con `X`, y en cambio hay `CrearObjeto("X")`. Ejemplo: `colorytalle_colaboradorCheques`. |
| **D4** | Diagnóstico: literal de fábrica sin ninguna candidata | Warning. |
| **D5** | Diagnóstico: `OF lib.prg` que no coincide con el archivo real de la clase padre | Warning. |

#### 6.7.1 Ayuda al escribir: reglas de F8 y F9

**Signature Help (F8):**

- Se dispara con `(` y `,` (`triggerCharacters`), y se vuelve a calcular con `)` (`retriggerCharacters`), para que se cierre o pase a la llamada externa.
- **Parámetro activo:** se cuentan las comas **del nivel de paréntesis de la llamada actual**, desde la posición del cursor hacia atrás. No se cuentan las comas que están:
  - dentro de strings (`"…"`, `'…'` y `[…]` cuando es string, con la misma regla de contexto que el parser, sección 6.3);
  - dentro de llamadas anidadas o de subíndices: en `Foo( a, Bar( b, c ), | )` el parámetro activo de `Foo` es el 3º;
  - en comentarios `&&`.
- La llamada puede ocupar varias líneas unidas por `;`. El cálculo trabaja sobre la línea lógica.
- **Resolución de la firma:** usa la misma resolución que F1 (`this.`, `dodefault`, receptor con tipo inferido o fallback por nombre). Si hay varios candidatos (overrides con firmas distintas o resolución heurística), devuelve varias firmas: primero la de la clase más cercana, y el resto se recorre con ↑/↓. Con resolución heurística, la firma lo indica.
- **Origen de los parámetros:** `function X( tcA as String, tnB )` o `LPARAMETERS`/`PARAMETERS` como primera sentencia ejecutable del cuerpo (puede tener comentarios antes). La descripción sale de `Parametros:` del `NOTE` (o del ancestro más cercano que lo tenga), emparejada por nombre.
- Si se escriben más argumentos que parámetros, no se resalta ninguno. F8 no diagnostica la cantidad de argumentos: los parámetros omitidos son válidos en VFP (`PCOUNT()`), y el exceso solo falla en runtime.

**Aceptar una completion (F9):**

- El ítem de un método se inserta como snippet `Nombre($0)` y lleva el comando `editor.action.triggerParameterHints`, así al aceptar con Tab o Enter quedan los paréntesis puestos y se abre F8 enseguida.
- Si a la derecha del cursor ya hay `(`, se inserta solo el nombre (no se duplican paréntesis).
- Las propiedades se insertan sin paréntesis.

**Catálogo de funciones nativas de VFP (opcional, acotado):**

- Un JSON embebido (`server/data/vfp-native-functions.json`) con firma y descripción breve de las funciones nativas, que alimenta solo a F8 (no a la completion; ver 6.10).
- **No se cubre todo el lenguaje.** Se eligen entre 60 y 80 funciones: las de más uso real en los repos Organic (se miden con un conteo sobre los PRG de negocio) más las de parámetros confusos (`STRTRAN`, `SUBSTR`, `PADL`/`PADR`, `AT`/`ATC`, `INLIST`, `BETWEEN`, `SEEK`, `IIF`, `TRANSFORM`, `ALINES`, `GETWORDNUM`).
- Las descripciones se redactan en español con texto propio. No se copia la ayuda de Microsoft.
- No bloquea ninguna fase: si el catálogo no existe, F8 funciona igual para el código Organic.

### 6.8 Integración con agentes IA (opcional, alto valor)

El índice se puede publicar como **servidor MCP** (reutilizando el repo vacío `c:\LinceV3\mcp.server`) con herramientas como:
- `organic_resolve_factory(metodo, literal, producto)`
- `organic_class_hierarchy(clase)`
- `organic_find_overrides(clase, metodo)`
- `organic_get_doc(simbolo)`

Con eso, Claude Code y otros agentes dejan de usar `grep` para estas preguntas, y el `NOTE` se convierte en documentación que leen tanto las personas como los agentes, como ya pretende `developer.md:412`.

### 6.9 Rendimiento

- **Indexación inicial:** de T1 + T2 de negocio (~3.700 PRG en total) se esperan **< 20 s** con un pool de workers, y de los generados en modo `headers` **< 60 s** con streaming (se leen solo las líneas que matchean `^\s*(define class|(protected |hidden )?(function|procedure))`).
- **Cache persistente** por archivo (mtime + tamaño) en `context.storageUri`. Se recarga en caliente al guardar (file watcher).
- **Sin bloqueos:** las consultas responden con el índice parcial mientras indexa (con indicador de progreso). Todas las operaciones se pueden cancelar.
- **Generados en modo `none`:** se resuelve `Din_X` buscando el archivo `Din_X.prg` por nombre, sin abrirlo hasta que hace falta.

### 6.10 Fuera de alcance

- Ejecutar código o conectarse al runtime VFP (todo es estático).
- Resolver macros (`&`), `EVALUATE` o nombres de clase calculados.
- Editar VCX/SCX.
- Refactors (rename) en la primera versión. Un rename seguro necesita referencias exactas, y en VFP no se pueden garantizar.
- **Completion general de identificadores sin `.`** (variables, funciones sueltas, comandos). VS Code ya sugiere las palabras del archivo y los asistentes IA (Claude Code, Copilot) completan en línea; un provider propio competiría con ambos, agregaría ruido a la lista y exigiría distinguir contextos (comando, expresión, string) con poco beneficio. La completion se limita a F9 (miembros) y F9b (literales de fábrica).
- **Catálogo completo de funciones nativas de VFP** (unas 400). Costo alto de redacción y mantenimiento para funciones que el equipo ya conoce; se reemplaza por el catálogo acotado de 6.7.1.

---

## 7. Plan de implementación (especificación para un agente IA)

### 7.0 Reglas para el agente

- Trabajar en `c:\LinceV3\ZooLogicSA.VCExtension`, en una rama propia. **Ese repo tiene cambios sin commitear en `package.json` y `src-ts/testing/`: no pisarlos.** Revisar `git status` antes de empezar.
- TypeScript estricto. Tests con Jest (`jest.config.js` ya existe). Cada provider lleva tests sobre fixtures.
- **Fixtures:** copiar a `test/fixtures/organic/` versiones reducidas (convertidas a 1252) de los casos de la sección 7.8. No referenciar `c:\LinceV3` desde los tests.
- Nunca escribir `.prg` desde la extensión. Leer siempre con Windows-1252.
- No romper el Outline ni el Test Controller existentes.

### Fase 0: preparación (1-2 días)

1. Corregir `src/services/vfpOutline/appSymbolsParser.js` para aceptar ≥ 5 columnas (v2.5 tiene 8, v2.6 tendrá 10) y mapear cada columna con nombre. **Aceptación:** test que parsea líneas reales v2.5 de `Organic.Core.symbols`.
2. Crear el esqueleto LSP (`server/`, cliente en `src-ts/language/client.ts`) y registrarlo para `foxpro`.
3. Documentar en el README que `vsc-f12-vfp` queda obsoleta (choca con la keybinding F12) y agregar un aviso si está instalada.

### Fase 1: parser + índice local + navegación básica (1-2 semanas)

1. Lexer de líneas lógicas y parser (sección 6.3), con rangos 0-based de LSP.
2. Parser de `NOTE` (sección 5.2) y asociación con la declaración.
3. `SymbolIndex` en memoria para T1 (sin generados) y cache persistente.
4. Providers: DocumentSymbol (reemplaza al Outline), Definition para `this.`, `dodefault`, `AS/OF Clase` y nombres de clase en `DEFINE CLASS … AS`; Hover con firma + `NOTE`; Workspace Symbol.
5. Diagnósticos D1 y D2, con quick fix.
6. Signature Help (F8, reglas de 6.7.1) para lo que no necesita inferencia de tipos: `this.Metodo(`, `dodefault(` y funciones/procedimientos del mismo archivo o del índice T1. Se adelanta a esta fase porque el parser y el índice ya tienen las firmas y el `NOTE`, y el costo nuevo es solo el conteo de comas.

**Aceptación (Drawing):**
- Hover sobre `ObtenerLista` en `ComboListaDinamica.prg` muestra la categoría `Generacion`, los dos parámetros y el retorno.
- Al escribir `this.ObtenerLista(` dentro de `ComboListaDinamica`, aparece la firma con `tcEntidad` en negrita y su descripción del `NOTE`; después de escribir `,` pasa a `tcAtributo`.
- En `Foo( a, Bar( b, c ), | )` el parámetro activo de `Foo` es el 3º; en `Foo( "x,y", | )` es el 2º.
- Una llamada partida en dos líneas con `;` mantiene el parámetro activo correcto.
- F12 sobre `ColaboradorListaDinamica` en `as ColaboradorListaDinamica of ColaboradorListaDinamica.prg` abre `ColaboradorListaDinamica.prg:1`.
- Un fixture con `NOTE …;` como última línea antes de `function` produce D2.

### Fase 2: multi-repo, producto y fábricas (2 semanas)

1. Modelo de workspace (sección 6.2): detectar P, leer `AppReference`, `sourceRoots`, `.symbols` y stubs.
2. Capas T2, T3 y T4 con prioridad, y procedencia en el hover.
3. `FactoryResolver` con reglas JSON (sección 6.4), `porProducto` en el hover y F12 multi-destino sobre literales.
4. Índice de generados en modo `headers` y resolución por nombre de archivo.
5. Extracción automática de las tablas `goServicios.<Prop>` y `go*` (sección 6.5).

**Aceptación:**
- En **Drawing**, F12 sobre `"ColaboradorListaDinamica"` en `ComboListaDinamica.prg:32` va a `ColaboradorListaDinamica.prg`, y el hover lista la resolución por producto (Feline → `Felino_…`, ColorYTalle → `ColorYTalle_…`, ZL → `ZL_…`), siempre que estén configurados como `downstreamRoots`.
- En **Dragonfish**, `_screen.zoo.InstanciarEntidad("Cliente")` → `EntColorYTalle_Cliente.prg` (T1), con candidatas `Ent_cliente` (Feline, T2/T3) y `Din_EntidadCliente`.
- En **Feline**, `InstanciarComponente("ComponenteCajero")` → `Felino\Ventas\ComponenteCajero.prg`, y su padre `Din_ComponenteCajero` en Generated.
- En **Feline sin fuentes de Core** (`sourceRoots` vacío), hover sobre `goServicios.Mensajes.` muestra la clase `Mensajes` con procedencia `Organic.Core.app`, y F12 abre el stub o la ruta del `.symbols`.

### Fase 3: implementación, referencias y jerarquía (1-2 semanas)

1. Grafo de herencia inverso sobre todas las capas + `downstreamRoots`.
2. Implementation (F2), TypeHierarchy (F5) y CodeLens (F7).
3. References (F3): exactas + heurísticas agrupadas; literales de fábrica como referencias de la clase.
4. Diagnósticos D3, D4 y D5.

**Aceptación:**
- Ctrl+F12 sobre `ObtenerConcepto` en `ColaboradorListaDinamica.prg` (Drawing con `downstreamRoots` de Feline, Dragonfish y ZL) lista 3 overrides.
- Shift+F12 sobre la clase `ColaboradorListaDinamica` incluye `ComboListaDinamica.prg:32` (literal de fábrica) y las tres `DEFINE CLASS … AS`.
- D3 marca `colorytalle_colaboradorCheques.PRG` como inalcanzable por fábrica, con un link a `entcolorytalle_comprobantedecaja.PRG:121`.

### Fase 4: inferencia, completion y signature help (2 semanas)

1. Inferencia de tipos (sección 6.5) con locales, propiedades, `#if .f.` y asignaciones desde fábricas.
2. Completion de miembros (F9) con inserción de paréntesis y apertura de F8 (6.7.1).
3. Signature Help (F8) extendido a receptores con tipo inferido, firmas cross-repo (T2-T4) y varias firmas cuando hay overrides.
4. Completion de literales de fábrica (F9b).
5. Doc heredada en el hover y en F8 (el ancestro más cercano con `NOTE`).
6. *(Opcional, no bloquea)* Catálogo acotado de funciones nativas para F8 (6.7.1).

**Aceptación:**
- `local loEnt` + `loEnt = _screen.zoo.InstanciarEntidad("Valor")` + `loEnt.` en Feline ofrece los miembros de `Ent_Valor` y `Din_EntidadValor`.
- Al aceptar un método con Tab quedan `()` con el cursor adentro y se abre la ayuda de parámetros; si ya había `(` a la derecha, no se duplica.
- Signature help de `loCombo.ObtenerLista(` (receptor con tipo inferido) muestra la descripción de `tcEntidad`.
- En Dragonfish, `_screen.zoo.InstanciarEntidad("Cli|")` ofrece `Cliente` con detalle `EntColorYTalle_Cliente`.
- Si el catálogo nativo existe: `STRTRAN(` muestra sus parámetros y resalta el actual.

### Fase 5: dovfp y VCX (en paralelo; requiere el repo dovfp)

1. `.symbols` v2.6 (línea + doc) y stubs con `NOTE` (sección 6.6). Verificar la compatibilidad de `MapaClasesSymbols` en Core y de `MockIndexService`.
2. Lector VCX/SCX en Node (DBF + FPT). Del registro de clase, usar los campos `CLASS`, `BASECLASS`, `CLASSLOC`, `OBJNAME`, `PARENT`, `METHODS` (memo con `PROCEDURE …`), `PROPERTIES` y `RESERVED3` (propiedades y métodos propios). Navegar a VCX abre una vista de solo lectura generada (`foxpro-vcx:` URI) con el código de los métodos.

**Aceptación:** desde Feline, sin fuentes de Core, el hover sobre un método de Core muestra su `NOTE` (cuando lo tenga) leído del `.symbols` v2.6.

### Fase 6 (opcional): MCP

Exponer el índice como herramientas MCP (sección 6.8).

### 7.8 Casos de prueba de referencia (fixtures)

| Caso | Archivos de origen |
|---|---|
| Docstring `NOTE` completo y trampa del `;` | Drawing `Dibujante\_Base\ComboListaDinamica.prg` |
| Cadena de colaborador por producto | Drawing `ColaboradorListaDinamica.prg`, Feline `Felino\_base\Felino_ColaboradorListaDinamica.prg`, Dragonfish `ColorYTalle\_Base\ColorYTalle_ColaboradorListaDinamica.prg`, ZL `Zl\_Base\ZL_ColaboradorListaDinamica.prg` |
| Entidad con tres niveles de precedencia | Dragonfish `ColorYTalle\Altas\entColorYTalle_Cliente.prg`, Feline `Felino\altas\ent_cliente.prg`, generado `Din_EntidadCliente.prg` |
| Componente | Feline `Felino\Ventas\ComponenteCajero.prg`, `Organic.Generated\generados\Din_ComponenteCajero.prg` |
| Clase de producto inalcanzable | Dragonfish `ColorYTalle\Ventas\colorytalle_colaboradorCheques.PRG` + `entcolorytalle_comprobantedecaja.PRG:121` |
| Padre en otro `.app` | Dragonfish `ColorYTalle\_Base\aplicacioncolorytalle.prg` (`LoadReference`) |
| Servicios globales | Core `Nucleo\_Base\serviciosaplicacion.PRG`, `aplicacionbase.prg:1752-1776` |
| `.symbols` v2.5 real | `Organic.Feline\Organic.BusinessLogic\packages\App\Organic.Core.symbols` (recortado) |
| Stub | `Organic.Feline\Organic.Tests.Unit\obj\Test\_dovfp_stubs\Organic.Drawing\colaboradorlistadinamica.prg` |

### 7.9 Riesgos

| Riesgo | Mitigación |
|---|---|
| Las reglas de fábrica cambian en Core | Reglas como datos (6.4) + test que compare contra `zoo.prg` (detecta cambios en `ObtenerNombreEntidadV2` y similares) |
| Volumen de `Organic.Generated` (GB) | Modo `headers` o `none` + resolución por nombre de archivo (6.9) |
| La convención `NOTE` no se aprueba o cambia | El parser es configurable (secciones y categorías) y tiene el fallback de comentarios clásicos |
| Precisión baja en código dinámico | Separar exacto de heurístico en la UI; nunca presentar una heurística como definición única |
| `.symbols` v2.6 rompe lectores existentes | Solo se agregan columnas al final; verificar `InstanceFactory.prg` antes de publicar dovfp |
| Encoding | Lectura 1252 centralizada en un único módulo `readPrg()`, con test que incluya `ñ` y acentos |

---

## 8. Recomendación final

1. **Empezar por las fases 0-2 en `zoo-tool-kit`.** Con eso ya se resuelven el 80 % de los casos del día a día: navegación de herencia cross-repo, resolución de fábricas por producto y hover con `NOTE`.
2. **Pedir en paralelo el cambio `.symbols` v2.6 + stubs con `NOTE` al equipo de dovfp.** Es chico y es lo que hace que la ayuda llegue a quien consume un `.app` sin sus fuentes.
3. **Formalizar la convención `NOTE`** (hoy es una propuesta en `Organic.Drawing\.claude\agents\developer.md`). Con la extensión mostrando el doc en el hover y marcando el error del `;` final, el incentivo para documentar es inmediato.
4. **Revisar aparte el caso `colorytalle_colaboradorCheques`**: hoy no se instancia por fábrica (sección 3.3).
