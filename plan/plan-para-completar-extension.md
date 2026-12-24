# Plan de versiones: 0.3.0 → 0.4.2

Estado: **en ejecución.** Este es el índice del plan. Cada paso se ejecuta con `/aplicar-paso <id>` o con la
instrucción "implementá el paso <id>". El procedimiento está al final de este documento y en
[.claude/commands/aplicar-paso.md](../.claude/commands/aplicar-paso.md).

Origen de las decisiones: [temas-version-siguiente.md](temas-version-siguiente.md) (V1–V4),
[pendientes-rename-formatting.md](pendientes-rename-formatting.md) y la etapa 2.

## Criterio rector
Sumar la mayor cantidad de funcionalidad posible sin que la extensión se vuelva lenta:
- lo imprescindible entra siempre;
- lo demás entra si cumple el presupuesto de rendimiento;
- si no lo cumple, queda detrás de un setting apagado por defecto o se posterga.

## Estrategia de producto
El asistente se usa solo o junto con zoo-tool-kit (las dos extensiones las mantiene el mismo equipo). Si
resulta productivo, sus funciones pasan a zoo-tool-kit, y este asistente queda para quien no la use.

Por eso la lógica va en el núcleo (`../Asistente-vfp/src/core`) y en el plugin (`src/zoo`), nunca en
`src/client/extension.ts`, salvo lo que es propio de VS Code (comandos, vistas, configuración del cliente).

## Presupuesto de rendimiento
Se mide con las trazas de P1.0 (`zoo.trace: "timing"`) en los archivos más grandes de Organic.Core y de
Organic.Dragonfish. Es criterio de aceptación de cada sub-paso.

El arranque se mide **completo** (`[timing] index`: raíces, cache, escaneo y `afterIndex`), no solo el
escaneo. El número anterior de esta tabla (~3,7 s) era el escaneo más `afterIndex`. La línea base del
22/12/2026, en un equipo del equipo de desarrollo y con cache, fue 5,7 s en Dragonfish y 5,2 s en Feline,
de los que 2,3 s y 1,8 s eran espera de la barra de progreso (H7 en
[hallazgos-pruebas.md](hallazgos-pruebas.md)). P1.0.1 sacó esa espera: el presupuesto de abajo es el
arranque sin ella, **a confirmar con una medición nueva en el equipo real**.

| Momento | Presupuesto |
|---|---|
| Al escribir (completion, signature help) | ≤ 100 ms |
| Diagnósticos al editar (con el debounce actual de 300 ms) | ≤ 300 ms en el archivo más pesado |
| Semantic tokens `/range` | ≤ 50 ms |
| Arranque con cache y memoria | ≤ +10 % respecto de la línea base de P1.0.1 (~3,4 s y ~0,6 GB en Dragonfish, a confirmar) |
| Bajo demanda (F2, Find References, comandos) | Sin presupuesto continuo |

## Pasos

Estados: `pendiente` · `en curso` · `aplicado`. Al aplicar un paso se anota el commit.

### Fase 0: documentación y comando
| Id | Paso | Estado | Commit |
|---|---|---|---|
| P0 | Este índice, las specs, las notas en `temas-version-siguiente.md`, el punto 4.4 del plan de agentes y el comando `/aplicar-paso` | aplicado | — |

### Fase 1: versión 0.3.0, pendientes previos
Spec: [etapa-2-completion-links-semantic-tokens.md](etapa-2-completion-links-semantic-tokens.md) (E2.1–E2.4 y
el anexo "Agregados 0.3.0").

| Id | Paso | Estado | Commit |
|---|---|---|---|
| P1.0 | Trazas de tiempo por handler (`zoo.trace`) | aplicado | `05933a4` · núcleo `e504dfc` |
| P1.0.1 | H7: la barra de progreso deja de bloquear el arranque | aplicado | |
| P1.1 | E2.1 completion sin punto, con `as` por contexto | pendiente | |
| P1.2 | E2.2 document links | pendiente | |
| P1.3 | E2.3 semantic tokens | pendiente | |
| P1.4 | E2.4 folding y selection range | pendiente | |
| P1.5 | `onEnterRules` para continuar `NOTE … ;` | pendiente | |
| P1.6 | `argTypeMismatch` con severidad `information` por defecto | pendiente | |
| P1.7 | Rename nivel 1: locales y parámetros | pendiente | |
| P1.8 | Rename nivel 2: métodos y propiedades | pendiente | |

Orden: P1.0 primero, porque mide todo lo demás. P1.7 va antes que P1.8. El resto puede ir en cualquier orden.

P1.0.1 no estaba en el plan original: sale de H7, que detectaron las trazas de P1.0. Entró antes que P1.1 para
que el resto de la fase se mida contra una línea base sin esos segundos de espera adentro.

### Fase 2: versión 0.3.1, herencia
Spec: [paso-0.3.1-herencia.md](paso-0.3.1-herencia.md).

| Id | Paso | Estado | Commit |
|---|---|---|---|
| P2.1 | Completar overrides al escribir `function` / `procedure` | pendiente | |
| P2.2 | Argumentos de `dodefault(` | pendiente | |
| P2.3 | Aviso "más argumentos que parámetros" en `dodefault()` | pendiente | |
| P2.4 | Aviso de variable no declarada | pendiente | |
| P2.5 | Mensajes de diagnóstico con formato parejo | pendiente | |

### Fase 3: versión 0.4.1, reglas de diagnóstico
Spec: [paso-0.4.1-reglas-diagnostico.md](paso-0.4.1-reglas-diagnostico.md).

| Id | Paso | Estado | Commit |
|---|---|---|---|
| P3.1 | Registro único de reglas | pendiente | |
| P3.2 | `zoo.diagnostics.rules`: severidad por regla | pendiente | |
| P3.3 | Supresión en el código | pendiente | |
| P3.4 | Tags `Unnecessary` y `Deprecated` en los usos | pendiente | |
| P3.5 | Comando "Analizar workspace" | pendiente | |
| P3.6 | Chequeo de tipo en asignaciones | pendiente | |
| P3.7 | Test de consistencia (registro, `package.json` y README) | pendiente | |

### Fase 4: versión 0.4.2, MCP y cache única
Spec: [paso-0.4.2-mcp.md](paso-0.4.2-mcp.md).

| Id | Paso | Estado | Commit |
|---|---|---|---|
| P4.1 | `serverInfo.version` desde `package.json` | pendiente | |
| P4.2 | Herramientas MCP nuevas | pendiente | |
| P4.3 | Resources MCP con las convenciones | pendiente | |
| P4.4 | Una sola cache para la extensión y el MCP | pendiente | |

## Procedimiento de cada sub-paso
1. **Preparar:**
   - leer este índice y la spec del paso;
   - verificar que los pasos anteriores de la fase estén `aplicado` (salvo que el orden de la fase diga otra cosa);
   - verificar el estado de los dos repos (`Asistente-vfp-zoo` y `../Asistente-vfp`): rama y cambios pendientes;
   - marcar el paso como `en curso`.
2. **Implementar** solo lo que dice la spec. Si aparece una decisión no prevista, detenerse y preguntar.
3. **Tests:** cubrir los criterios de la spec en `test/zoo.test.ts` (fixtures en `test/fixtures/organic`) y, si
   se toca el núcleo, en `../Asistente-vfp/test`.
4. **Verificar:** `npm run typecheck`, `npm test` y `npm run build` en los dos repos. Todo en verde y sin
   regresiones.
5. **Medir** contra el presupuesto, con `zoo.trace`, cuando el paso agrega trabajo al escribir, al editar o al
   arrancar. Si no lo cumple: optimizar, apagar por defecto o consultar.
6. **Documentar:** README (funcionalidades, configuración, diagnósticos) y la spec, si algo cambió al implementar.
7. **Cerrar:** marcar el paso como `aplicado` y proponer el mensaje de commit. Se commitea solo si se pide. Un
   sub-paso es un commit, en cada repo que se haya tocado.

## Cierre de cada fase
1. Todos los sub-pasos de la fase están `aplicado`.
2. Validación manual de la spec en Organic.Core y en Organic.Dragonfish.
3. Versión en `package.json` (0.3.0, 0.3.1, 0.4.1, 0.4.2), `npm run package` y prueba del `.vsix` instalado.
4. Hallazgos de la prueba en [hallazgos-pruebas.md](hallazgos-pruebas.md).
5. PR de la rama a `main`, solo si se pide.
6. La fase siguiente empieza con la anterior cerrada.

## Postergados (después de que el equipo pruebe la extensión)
- **V4.2, linter de consola.** Va como paso del pipeline de PR de la fase 4 (punto 4.4) del plan de agentes
  (`c:\Users\jrossano\Repositorios\AnalisisIA\plan\Plan-Mejora-Agentes-Feline-Dragonfish.md`), en Azure DevOps y con
  Infra. Diseño:
  - modo advertencia;
  - `--only-changed` (diff contra `origin/master`) en lugar de baseline;
  - salida JSON hacia los threads de la PR;
  - el hook `PostToolUse` recibe los diagnósticos del archivo editado.
  Requisitos del pipeline: Node, fuentes hermanas o `.symbols`, cache del índice entre ejecuciones y una forma de
  distribuir `dist/lint.js`.
- **V1.1–V1.4, resto del índice persistente.** Hay que evaluar con qué frecuencia se crean worktrees y clones
  nuevos (los usan los agentes) y si los ~27 s de la primera vez molestan.
- **Plugin de agentes y marketplace interno.** Qué del asistente conviene distribuir como plugin de Claude
  Code (el servidor MCP, los comandos, las convenciones como skill), qué se queda como extensión, y cómo
  avanzar con un marketplace local hasta que exista el interno de la empresa. Análisis en
  [plugin-de-agentes-y-marketplace.md](plugin-de-agentes-y-marketplace.md). Depende de **P4.4** (una sola
  cache para la extensión y el MCP): si el MCP se distribuye a todo el equipo, dos índices en memoria dejan
  de ser aceptables.
- **Barra de progreso del lado del cliente.** Alternativa completa a P1.0.1: hoy la barra la pide el servidor
  (`window/workDoneProgress/create`, un ida y vuelta), y P1.0.1 lo esquiva sin esperarlo. La forma limpia es
  que la UI la maneje el cliente con `vscode.window.withProgress` —que es local, sin ida y vuelta— y que el
  servidor solo avise por notificación cuándo empieza y termina. Elimina el problema de raíz y respeta el
  criterio de que lo propio de VS Code vive en `src/client/extension.ts` (el comando *Reindexar* ya lo usa
  así). Cuesta más: notificación nueva, manejo en los dos lados y que sirva también para el reindexado manual
  y el MCP. Se evalúa junto con C6, que define quién es dueño de qué.
- **C6, dueño de la configuración del lenguaje.** Se decide al integrar el asistente en zoo-tool-kit. Datos
  relevados:
  - las dos extensiones contribuyen el lenguaje `foxpro`, cada una con su gramática (`source.foxpro` y
    `source.foxpro.asistente`);
  - zoo-tool-kit define `folding.markers`; esta extensión define `indentationRules` y `wordPattern`;
  - hoy se complementan. En una misma clave, gana la extensión que carga última.
- **V4.3**, resto de las reglas nuevas.
- **V4.6**, refactors.
- **V4.7**, formateo.
- **V4.10**, ingeniería: CI con el `.vsix` como artefacto y walkthrough.
- **H6**, generados en Ctrl+T.
- **H1**, prioridad de las clases de test.
- **H5**, otras fuentes de tipo: propiedades con tipo, servicios y jerarquía.

## Descartados
- **Renombrar clases.** Implica renombrar el archivo, los literales de fábrica y la relación con los generados de
  adncli.
- **V4.8, Test Explorer.** zoo-tool-kit ya ejecuta los tests, con cobertura y exportación de resultados.
