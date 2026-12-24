# Plan: docstrings `NOTE` en Drawing, Feline y Dragonfish para probar la extensión Asistente VFP

## 1. Objetivo

Agregar bloques `NOTE` (docstrings) en las clases más usadas de **Organic.Drawing**, **Organic.Feline** y **Organic.Dragonfish**, para probar en VS Code la extensión *Asistente VFP* (+ plugin *Asistente VFP Zoo*): hover, signature help, doc heredada por la cadena de clases y diagnósticos de `NOTE`.

Es una **rama de prueba**. Solo se agregan comentarios: **no se cambia ni una línea de código**.

Core queda fuera de este plan.

---

## 2. Cómo funciona (lo mínimo que hay que saber)

- La extensión indexa como fuente todas las carpetas del workspace `settings.dragon2028.code-workspace` (Dragonfish, Feline, Core, Drawing, Generator), todas con la misma prioridad. Los stubs de `obj/` no se usan. Un `NOTE` escrito en Feline se ve al pasar el mouse desde Dragonfish.
- **Herencia de la doc**: si un método no tiene `NOTE` propio, el hover muestra el `NOTE` del ancestro más cercano que lo tenga, con el aviso "heredada de <Clase>". Un `NOTE` propio siempre gana. Los comentarios `*` o `&&` comunes no le ganan al `NOTE` del ancestro.
- Parser: `Asistente-vfp/src/core/parser/noteParser.ts`. Diagnósticos: `Asistente-vfp-zoo/src/zoo/diagnostics/zooDiagnostics.ts`.
- Ejemplo real a imitar: `Organic.Drawing/Organic.BusinessLogic/CENTRALSS/Dibujante/_Base/ComboListaDinamica.prg`.

### 2.1 Formato del bloque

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

Gramática:

```
NOTE [Categoria] Resumen de una linea. ;
     Detalle opcional (0..n lineas). ;
     Parametros: ;
         tcNombre - descripcion. ;
     Retorna: Tipo - descripcion. ;
     Ejemplo: ;
         loX = _Screen.zoo.CrearObjetoPorProducto( "Clase" )
```

- Todas las líneas terminan en ` ;` **menos la última**.
- Indentación: `NOTE<TAB>` al mismo nivel que la declaración y continuaciones con dos tabs extra, como en el ejemplo.
- `Parametros:`, `Retorna:` y `Ejemplo:` van sin acento y con dos puntos. Cada parámetro va como `nombre - texto`.

### 2.2 Categorías válidas (el primer `[...]` es obligatorio)

| Categoría | Cuándo usarla |
|-----------|---------------|
| `[Contrato]` | API pública estable que otros llaman: qué hace, qué garantiza |
| `[Dependencia]` | Crea, obtiene o devuelve objetos, servicios o colaboradores |
| `[Extension]` | Punto pensado para sobrescribir en subclases, o eventos para bindear (`Evento*`, hooks `Antes*`/`Despues*`) |
| `[Generacion]` | Lo invoca el código generado (`Din_*`) o el generador |
| `[Gotcha]` | Comportamiento no obvio o efecto colateral que conviene advertir |
| `[Obsoleto]` | No usar; indicar el reemplazo (la extensión lo tacha) |

---

## 3. Reglas duras (no negociables)

1. **Encoding Windows-1252.** Nunca usar `Edit` ni `Write` sobre `.prg`. Editar solo con PowerShell y `GetEncoding(1252)`; ver el script de la sección 6.
2. **Solo ASCII dentro del `NOTE`**: sin acentos ni ñ (`Numero`, `Parametros`, `anio`). Si no, aparece el diagnóstico N5.
3. **La última línea del `NOTE` NO termina en `;`.** Si termina en `;`, VFP se come la declaración siguiente y **la descarta en silencio**: el método desaparece del `.app` (diagnóstico D2). Es el error más peligroso del plan.
4. **El `NOTE` va pegado a la declaración.** Entre el `NOTE` y `function` / `define class` / propiedad solo pueden ir líneas en blanco, separadores `*-----` o etiquetas `*-- @tag`. Si hay comentarios `*` justo encima de la función, el `NOTE` va **entre** esos comentarios y la función, no arriba de ellos. Si no queda pegado, aparece D1 (NOTE huérfano).
5. **Nunca dentro del cuerpo de un método** (N4).
6. **`Parametros:` tiene que coincidir exactamente con la firma**: todos los parámetros y ninguno de más (N2). Si la función no tiene parámetros, se omite la sección.
7. **`Retorna:`** va solo si la función declara un tipo distinto de `Void`. Si es `as Void`, se omite (N3). Si la función no declara tipo pero devuelve algo, se puede documentar igual.
8. **No tocar** `Organic.Generated/`, `Din_*`, `obj/`, `bin/`, tests ni mocks.
9. **Contenido verídico**: leer el cuerpo del método antes de escribir. No inventar comportamiento; si algo no está claro, alcanza con un resumen corto. Nombrar efectos colaterales reales (mensajes, grabación, eventos que dispara).
10. **Excluidos explícitamente** (licenciamiento y protección; no documentar ni describir): en `ManagerFormularios`, `SetearS`, `Escribir`, `Leer`, `SetEnt`, `ObtDesEncEnt`, `Sefu1A`, `Sefu2A`, `SRE`, `PDBRMSE`, `Reparar`, `Feria`, `FeriadoLey23555`, `DesRegS`, `ArmBloq`, `PedirDBloq`, `ArmarCandado`, `ObtenerC`, `ObtenerActualizacion`, `ObtenerMF`, `ObS`, `IdM`, `SetearDO`, `VD`, `ObtenerClaveBlanqueoAdmin`, `IdV`, `Vdb`, `RegMod`, `ObtEntDCodDBloq`, `Fechar2`, `ObtenerELince`, `ObtenerClaveSalto`, `ObtenerBoxSalida`, `ObtenerRed`, `ObtenerClaveFecha`, `ObtenerClaveRestore`, `ObVerMod`, `SetearVersionModulos`, `LogueoSC`, `EsD`. El mismo criterio vale para cualquier otro método de claves, series, bloqueo o licencia.

---

## 4. Ramas

En cada repo (`Organic.Drawing`, `Organic.Feline`, `Organic.Dragonfish`):

```powershell
git status --short            # tiene que estar limpio; si no, frenar y avisar
git checkout master
git pull
git checkout -b PruebaExtensionVFP
```

> Drawing hoy está en `p40572---Organic.Drawing--Versionado`. Volver a `master` antes de crear la rama.
> No hacer push salvo que el usuario lo pida.

---

## 5. Alcance por repo

Criterio general: **clase** (un `NOTE` antes de `define class` con el rol de la clase) y sus **métodos públicos más usados**. Nada `protected` ni `hidden`, salvo que sea la pieza central de un punto de extensión. Alrededor de 8–15 `NOTE` por clase grande. Los métodos sugeridos se verificaron contra el fuente actual. Las clases marcadas "elegir" se completan leyendo el archivo.

Rutas relativas a `Organic.BusinessLogic/CENTRALSS/` de cada repo.

### 5.1 Organic.Drawing (capa visual)

| Clase / archivo | Métodos |
|---|---|
| `ManagerFormularios` — `Dibujante/_Base/managerformularios.prg` (servicio `goFormularios`) | Clase + `Mostrar`, `Procesar`, `ProcesarSubEntidad`, `ProcesarOpciones`, `ProcesarListado`, `ProcesarTransferencia`, `ProcesarExportacion`, `MostrarFormDuro`, `MostrarScx`, `MostrarScxSingleton`, `MostrarScxSegunEstilo`, `ObtenerNombreDeEstilo`, `TraerAlFrente`, `EsUnFormularioModal`, `EsUnFormularioVisible`. **Respetar las exclusiones de la regla 10.** |
| `Kontroler` — `Dibujante/Formularios/kontroler.prg` | Clase + `ObtenerControl`, `ObtenerRutaControl`, `ExisteControl`, `ManejarErrorProceso`, `Inicializar`, `LlenarInformacionUP`, `PerderFoco` |
| `KontrolerEdicion` — `Dibujante/Formularios/KontrolerEdicion.prg` | Clase + elegir 8–10 públicos del ciclo ABM (nuevo, modificar, grabar, cancelar, eliminar, buscar o equivalentes que existan). **No** documentar los que solo sobrescriben `Kontroler` sin cambiar el contrato: tienen que mostrar la doc heredada. |
| `ServicioControles` — `Dibujante/Formularios/ServicioControles.prg` | Clase + `Validar`, `ObtenerFoco`, `PerderFoco`, `SetearMascara`, `EsValorVacio`, `AgregarEvento`, `AgregarEventoGenerico`, `Buscar`, `EsUnControlSeteable`, `ObtenerProximoControl` |
| `zooformulario` — `Dibujante/ClasesVisuales/zooformulario.prg` | Clase + elegir 5–8 públicos de uso frecuente |

`ComboListaDinamica` y `ColaboradorListaDinamica` ya tienen `NOTE`: no tocarlos; sirven de referencia.

### 5.2 Organic.Feline (reglas de negocio)

| Clase / archivo | Métodos |
|---|---|
| `Ent_Comprobante` — `Felino/Ventas/ent_comprobante.prg` (hereda de `Din_Comprobante`, generado) | Clase + `Nuevo`, `Modificar`, `Cancelar`, `Eliminar`, `Validar`, `AntesDeGrabar`, `DespuesDeGrabar`, `DespuesDeAnular`, `Setear_MonedaComprobante`, `PermiteEmitirMonedaExtranjera`, `PedirCotizacionParaLaFechaDelComprobante`, `ValorPermitidoParaComprobante`, `SoportaPromociones`, `EsComprobanteDeCaja`, `HayBasadoEn`, `NuevoBasadoEn`, `RecalcularPorCambioDeListaDePrecios`, `GenerarAutomaticamenteNuevoEnBaseAInterviniente`. Eventos con `[Extension]`: `EventoNoHayStock`, `EventoAlcanzoMinimoDeReposicion`. |
| `AplicacionFelino` — `Felino/_base/aplicacionfelino.prg` (hereda `AplicacionBase` de Core) | Clase + `Iniciar`, `ObtenerSucursalDefault`, `DespuesDelLogin`, `AgregarReferencias`, `IniciarMenuPrincipal`, `Salir`, `ReiniciarServicios`, `ObtenerControladorFiscal`, `ObtenerInstanciaControladorfiscal`, `VerificarControladorFiscal`, `UtilizaCF` |
| `Ent_Cliente` — `Felino/altas/ent_cliente.prg` | Clase + `Inicializar`, `ValidacionBasica` y 5–8 públicos de validación o consulta más usados |
| `Ent_Articulo` — `Felino/altas/ent_articulo.prg` | Clase + 5–8 públicos más usados |

### 5.3 Organic.Dragonfish (indumentaria, extiende Feline)

| Clase / archivo | Métodos |
|---|---|
| `AplicacionColoryTalle` — `ColorYTalle/_Base/aplicacioncolorytalle.prg` (hereda `AplicacionFelino`) | Clase + `Iniciar` (con `NOTE` **propio**, para probar que gana sobre el de Feline), `TargetModeDebug`, `ObtenerMesAnioDeCompilacionDeLaVersionActual`, `EvaluarHubEcommerceDesatendidoPorCambioDeParametro`, `EjecutandoSalidaDelSistema`. **Dejar SIN `NOTE`**: `ObtenerSucursalDefault`, `DespuesDelLogin`, `AgregarReferencias`, `IniciarMenuPrincipal`; tienen que heredar la doc de Feline. |
| `EntColoryTalle_Cliente` — `ColorYTalle/Altas/entColorYTalle_Cliente.prg` (hereda `Ent_Cliente`) | Clase + `Validar_Nrodocumento`, `ValidarDNI`, `EsPasaporte`, `CaracteresRepetidos`, `ValidarNombre`, `ValidarNombreConsumidorFinal`, `CompletarNombre`, `ObtenerSexo`. **Dejar SIN `NOTE`**: `Inicializar` y `ValidacionBasica` (herencia desde Feline). |
| `ColaboradorComprobantes` — `ColorYTalle/_Base/colaboradorcomprobantes.prg` | Clase + `AccederAlComprobanteSeleccionado`, `ProcesarFormulario`, `ObtenerEntidad`, `ObtenerEntidadAdicional`, `DeboAbrirUnFormularioNuevo` |
| Opcional: `EjecutorDragonfishServicioRest` — `ColorYTalle/API/EjecutorDragonfishServicioRest.prg` | Clase + 3–5 públicos principales |

---

## 6. Procedimiento por archivo

1. Leer el archivo completo. Para cada método elegido, leer su cuerpo y anotar qué hace, sus parámetros reales y su tipo de retorno.
2. Redactar el bloque respetando la sección 2 y las reglas de la sección 3.
3. Insertarlo con este helper de PowerShell. El helper valida unicidad, ASCII y la regla del `;` final, y conserva encoding y fin de línea:

```powershell
function Add-VfpNote {
    param(
        [Parameter(Mandatory)][string]$Path,
        # Regex de la línea de declaración, p.ej. '^\s*(protected\s+|hidden\s+)?function\s+ObtenerControl\b'
        #                               o '^\s*define\s+class\s+Kontroler\b'
        [Parameter(Mandatory)][string]$DeclPattern,
        # Filas SIN 'NOTE' ni ';' finales. Fila 0 = "[Categoria] Resumen". Usar "`t" al inicio para sub-indentar (parámetros).
        [Parameter(Mandatory)][string[]]$Rows
    )
    $enc  = [System.Text.Encoding]::GetEncoding(1252)
    $text = [System.IO.File]::ReadAllText($Path, $enc)
    $nl   = if ($text.Contains("`r`n")) { "`r`n" } else { "`n" }
    $lines = [System.Collections.Generic.List[string]]::new([string[]]($text -split "`r?`n"))

    foreach ($r in $Rows) { if ($r -match '[^\x00-\x7F]') { throw "Fila no ASCII: $r" } }
    if ($Rows[-1].TrimEnd().EndsWith(';')) { throw "La ultima fila no puede terminar en ';'" }
    if ($Rows[0] -notmatch '^\[(Contrato|Dependencia|Extension|Generacion|Gotcha|Obsoleto)\]\s') { throw "Falta categoria valida" }

    $hits = @(for ($i = 0; $i -lt $lines.Count; $i++) { if ($lines[$i] -match $DeclPattern) { $i } })
    if ($hits.Count -ne 1) { throw "${Path}: '$DeclPattern' coincide $($hits.Count) veces" }
    $at = $hits[0]
    if ($at -gt 0 -and $lines[$at - 1] -match '^\s*NOTE\b|;\s*$') { throw "La linea anterior ya es un NOTE o termina en ';' (revisar a mano)" }

    $indent = [regex]::Match($lines[$at], '^\s*').Value
    $block = for ($k = 0; $k -lt $Rows.Count; $k++) {
        $prefix = if ($k -eq 0) { "${indent}NOTE`t" } else { "${indent}`t`t" }
        $suffix = if ($k -lt $Rows.Count - 1) { ' ;' } else { '' }
        $prefix + $Rows[$k] + $suffix
    }
    $lines.InsertRange($at, [string[]]$block)
    [System.IO.File]::WriteAllText($Path, ($lines -join $nl), $enc)
}
```

Ejemplo de uso:

```powershell
Add-VfpNote -Path 'C:\LinceV3\Organic.Drawing\Organic.BusinessLogic\CENTRALSS\Dibujante\Formularios\kontroler.prg' `
  -DeclPattern '^\s*function\s+ObtenerControl\b' `
  -Rows @(
    '[Contrato] Devuelve el control del formulario asociado a un atributo de la entidad.',
    'Parametros:',
    "`ttcAtributo - Nombre del atributo (ej. 'Cliente' o 'Detalle.Articulo').",
    'Retorna: Object - el control; ver el cuerpo para el caso en que no existe.'
  )
```

> Cuidado con las comillas: en PowerShell, `'...'` es literal; usar `"..."` solo cuando haga falta `` `t ``.
> El patrón con `\b` evita confundir `Validar` con `Validar_Nrodocumento` o `ValidarDNI`.
> Si la función tiene comentarios `*` justo encima, el helper inserta el `NOTE` entre esos comentarios y la función, que es lo correcto (regla 4).

---

## 7. Verificación (por repo, antes de commitear)

1. **Solo se agregaron líneas**:
   ```powershell
   git diff --numstat                          # columna de borrados = 0 en todos los archivos
   git diff -U0 | Select-String '^-[^-]'       # tiene que salir vacío
   ```
2. **Encoding intacto**: revisar `git diff` buscando mojibake (`Ã`, `ï¿½`). Si aparece, `git checkout -- <archivo>` y rehacer.
3. **Ningún `NOTE` termina en `;` antes de una declaración**: en cada bloque agregado, la última fila no tiene `;`.
4. **Compilación** en cada repo tocado:
   ```bash
   dovfp build -build_force 1
   ```
   Si falla, revisar primero los `;` de los `NOTE`.
5. **Diagnósticos de la extensión**: abrir cada archivo tocado en VS Code y confirmar que en *Problems* no hay N1, N2, N3, N4, N5, D1 ni D2 sobre los bloques nuevos.

## 8. Commit

Un commit por repo, sin push:

```
Docstrings NOTE en clases principales para probar la extension Asistente VFP
```

---

## 9. Escenarios a probar en el editor (checklist para el usuario)

| # | Dónde | Qué se espera |
|---|-------|---------------|
| 1 | En un `.prg` de Dragonfish, hover sobre `goFormularios.Mostrar(` | Doc de `ManagerFormularios.Mostrar` con procedencia Organic.Drawing |
| 2 | Signature help al tipear `goFormularios.MostrarScx(` | Parámetros con su descripción del `NOTE` |
| 3 | Hover sobre `ObtenerSucursalDefault` en `aplicacioncolorytalle.prg` | Doc de Feline con "heredada de AplicacionFelino" |
| 4 | Hover sobre `Iniciar` en `aplicacioncolorytalle.prg` | Su `NOTE` propio, no el de Feline |
| 5 | Hover sobre `ValidacionBasica` en `entColorYTalle_Cliente.prg` | Doc heredada de `Ent_Cliente` |
| 6 | Hover sobre una variable `loComprobante as ent_comprobante of ent_comprobante.prg` y sus métodos | Resumen de la clase y de los métodos |
| 7 | En `KontrolerEdicion`, hover sobre un método que solo sobrescribe `Kontroler` | Doc heredada de `Kontroler` |
| 8 | Agregar a propósito un `;` al final de un `NOTE` (sin guardar) | Error D2 con quick fix "quitar `;`" |
| 9 | Quitar a propósito un parámetro de `Parametros:` | Warning N2 con quick fix para agregar los faltantes |
| 10 | Hover sobre algo de `AplicacionBase` (Core) desde Feline o Dragonfish | Si Core tiene sus `NOTE` en el workspace, la cadena se ve completa: Core → Feline → Dragonfish |
