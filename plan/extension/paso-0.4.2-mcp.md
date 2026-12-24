# Fase 4 (versión 0.4.2): MCP y cache única

Repos: `Asistente-vfp-zoo` y el núcleo `../Asistente-vfp`. Requiere la fase 3 (0.4.1) cerrada: `organic_diagnostics`
usa el registro de reglas. Índice: [plan.md](plan.md). Origen: V4.9 y V1.5 de
[temas-version-siguiente.md](temas-version-siguiente.md).

## Objetivo
- Darle al agente de IA lo que la extensión ya sabe y el MCP todavía no expone: referencias, llamadas,
  diagnósticos, el tipo en una posición y los servicios.
- Que la extensión y el MCP compartan una sola cache del índice.

Contexto: el plan de agentes (fase 5, agente revisor de PRs) puede usar estas herramientas para revisar con
información real en lugar de `grep`.

## Estado actual
- `src/mcp/server.ts`: servidor MCP por stdio, con 5 herramientas de consulta (`organic_resolve_factory`,
  `organic_class_hierarchy`, `organic_find_overrides`, `organic_get_doc`, `organic_find_class`) sobre el índice
  headless (`src/zoo/headless.ts`).
- La versión del servidor está fija en `0.1.0` (`serverInfo`).
- **Dos caches del mismo índice:**
  - la extensión, en el `workspaceStorage` de VS Code (`index-cache.json` bajo `storagePath`, en
    `../Asistente-vfp/src/core/lspHost.ts`);
  - el MCP, en `%TEMP%\asistente-vfp-zoo\mcp-<hash de los argumentos>.json`.

  Cada una ocupa ~170 MB en Dragonfish, y cada una paga los ~27 s de la primera indexación.

## Requerimientos

### P4.1 Versión del servidor
- `serverInfo.version` toma la versión de `package.json` en el build (esbuild `define`), igual que la extensión.
- **Test:** la respuesta a `initialize` trae la versión del `package.json`.

### P4.2 Herramientas nuevas
Todas reutilizan las funciones de la extensión sobre el índice headless, sin lógica duplicada. Los resultados van
como texto legible para el agente: una línea por resultado, `archivo:línea (capa)`, igual que las herramientas
actuales.

| Herramienta | Parámetros | Devuelve | Reutiliza |
|---|---|---|---|
| `organic_find_references` | `simbolo` (`Clase`, `Clase.Miembro`), `incluir_heuristicas?` (por defecto `false`) | Referencias exactas agrupadas por archivo y, si se pide, las heurísticas aparte | `findReferences` (`src/zoo/features/references.ts`) |
| `organic_call_hierarchy` | `simbolo` (`Clase.Metodo`), `direccion` (`entrantes` \| `salientes`) | Métodos que llaman (o que son llamados), con la línea de cada llamada | `incomingCalls` / `outgoingCalls` (`src/zoo/features/callHierarchy.ts`) |
| `organic_diagnostics` | `archivo` | Diagnósticos del archivo leído del disco: código, severidad, línea y mensaje, con la severidad efectiva del registro (P3.1) | Diagnósticos del núcleo y del plugin |
| `organic_type_at` | `archivo`, `linea`, `columna` (base 1) | Tipo deducido de la expresión en esa posición (clase o tipo primitivo), las candidatas por producto y si es heurístico | `buildCursorContext` y el `Resolver` (igual que hover e inlay hints) |
| `organic_resolve_service` | `nombre` (`goServicios.X` o `goX`) | Clase del servicio para el producto activo y archivo de la clase | Tabla de servicios (`src/zoo/organic/servicesTable.ts`) |

- **Severidades de `organic_diagnostics`:** por defecto, las del registro. Con `--settings <archivo>` (por
  ejemplo, el `.code-workspace` del proyecto), se aplica su `zoo.diagnostics.rules`.
- **Errores:** si el símbolo o el archivo no existen, se responde con un mensaje claro, como `classOrError`. No se
  lanza una excepción sin manejar.
- **Tests:** un test por herramienta sobre los fixtures de `test/fixtures/organic`, llamando a `callTool` igual que
  el cliente MCP.

### P4.3 Resources MCP: convenciones
- `organic://convenciones/note`: la convención `NOTE` (categorías, `Parametros:`, `Retorna:` y las reglas `N*`),
  generada desde el registro de reglas y `zoo.note.categories`.
- `organic://reglas`: la tabla de reglas de diagnóstico (código, severidad y descripción).
- `organic://convenciones/developer`: el `developer.md` del proyecto, si existe. Se busca en
  `<raíz activa>/.claude/agents/developer.md` y, si no está, en el de Organic.Core (por ejemplo,
  `c:\LinceV3\Organic.Core\.claude\agents\developer.md`). Si no hay ninguno, el resource no se lista.
- **Capacidad:** `resources` en `initialize`; `resources/list` y `resources/read`.
- **Tests:** `resources/list` trae los tres (o dos sin `developer.md`); `resources/read` devuelve el contenido.

### P4.4 Una sola cache para la extensión y el MCP
- **Ubicación común**, por usuario y no por workspace: `%LOCALAPPDATA%\asistente-vfp-zoo\index-cache\`. Se puede
  cambiar con `zoo.cache.location` en la extensión y con `--cache-dir` en el MCP.
- **Mismo formato y misma clave:** las entradas ya son por archivo (ruta, mtime y tamaño, en 32 shards, en
  `ParseCache` de `../Asistente-vfp/src/core/index/workspaceScanner.ts`). La clave de configuración (`callNames`,
  `fallbackComments` y `CACHE_VERSION`) separa las caches incompatibles en subcarpetas.
- **Efecto adicional:** como la cache es por archivo, un repo hermano (por ejemplo, Organic.Core) indexado desde un
  workspace sirve también para otro workspace y para el MCP.
- **Concurrencia:**
  - **escritura:** cada shard se escribe en un archivo temporal y se renombra, que es atómico en NTFS. Un archivo
    de lock por shard evita que dos procesos escriban el mismo shard a la vez. Si el lock está tomado, ese shard
    se guarda en la próxima pasada;
  - **lectura:** sin lock. Un shard ilegible se descarta y se reparsea.
- **Limpieza:** al guardar, se quitan las entradas de los archivos que ya no existen, solo bajo las raíces que ese
  proceso indexó.
- **Migración:** las caches viejas (`workspaceStorage` y `%TEMP%\asistente-vfp-zoo`) se ignoran. El log avisa una
  vez que se pueden borrar.
- **Tests:**
  - dos `ParseCache` sobre la misma carpeta (simulando la extensión y el MCP) comparten las entradas;
  - una escritura concurrente no corrompe un shard;
  - un shard dañado se descarta sin error.
- **Medición:** en Dragonfish, el MCP arranca con la cache de la extensión en un tiempo cercano a los ~3,7 s con
  cache (en lugar de ~27 s), y el disco usado baja a una sola copia.

## Criterios de aceptación
- Tests de cada requerimiento. `npm test` y `npm run typecheck` en verde en los dos repos, sin regresiones.
- README:
  - tabla de herramientas MCP con las nuevas;
  - sección de resources;
  - ubicación de la cache y `zoo.cache.location` / `--cache-dir`;
  - tiempos actualizados.

## Validación manual
- `claude mcp add organic -- node dist/mcp.js --root c:\LinceV3\Organic.Dragonfish` y, desde Claude Code:
  - pedir las referencias de un método de Core;
  - pedir los diagnósticos de un archivo con avisos;
  - pedir el tipo de `this.oX` en una línea concreta.
- Abrir Dragonfish en VS Code y después arrancar el MCP: el log del MCP muestra archivos desde la cache, no
  parseados.

## Riesgos y notas
- **Seguridad:** todas las herramientas son de solo lectura. `organic_diagnostics` y `organic_type_at` leen
  archivos solo dentro de las raíces indexadas. Una ruta fuera de ellas se rechaza.
- **Cache compartida entre versiones:** si una versión nueva cambia `CACHE_VERSION`, usa otra subcarpeta. Dos
  versiones instaladas no se pisan.
