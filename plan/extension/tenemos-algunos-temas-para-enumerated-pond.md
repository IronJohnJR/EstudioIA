# Plan de versiones de Asistente VFP Zoo: 0.3.0 → 0.4.2

## Contexto
Después de la 0.2.2 se revisaron con el usuario:
- los temas de `.docs/temas-version-siguiente.md` (V1–V4);
- la etapa 2, especificada pero sin implementar (`.docs/etapa-2-completion-links-semantic-tokens.md`);
- los pendientes de `.docs/pendientes-rename-formatting.md`;
- el plan de agentes `c:\Users\jrossano\Repositorios\AnalisisIA\plan\Plan-Mejora-Agentes-Feline-Dragonfish.md`.

Las decisiones están tomadas. Este plan se ejecuta en **fases consecutivas**. La fase 0 escribe la
documentación y el comando de ejecución. Las fases 1 a 4 implementan una versión cada una, sub-paso por
sub-paso, con la instrucción "implementá el paso X" o `/aplicar-paso X`.

**Criterio rector:** sumar la mayor cantidad de funcionalidad posible sin que la extensión se vuelva lenta. Lo
imprescindible entra siempre. Lo demás entra si cumple el presupuesto; si no lo cumple, queda detrás de un
setting apagado o se posterga.

**Estrategia de producto:** el asistente se usa solo o junto con zoo-tool-kit (las mantiene el mismo equipo).
Si resulta productivo, sus funciones pasan a zoo-tool-kit, y este asistente queda para quien no la use. Por
eso la lógica va en el núcleo (`../Asistente-vfp/src/core`) y en el plugin (`src/zoo`), nunca en
`src/client/extension.ts`, salvo lo que es propio de VS Code.

## Presupuesto de rendimiento (criterio de aceptación de cada sub-paso)
Medido en los archivos más grandes de Organic.Core y Organic.Dragonfish, con las trazas de P1.0:
| Momento | Presupuesto |
|---|---|
| Al escribir (completion, signature help) | ≤ 100 ms |
| Diagnósticos al editar (con debounce) | ≤ 300 ms en el archivo más pesado |
| Semantic tokens `/range` | ≤ 50 ms |
| Arranque con cache y memoria | ≤ +10 % respecto de la 0.2.2 (~3,7 s, ~0,8 GB en Dragonfish) |
| Bajo demanda (F2, Find References) | Sin presupuesto continuo |

---

## Fase 0: documentación y comando (sin código)
1. **`.docs/plan.md` (índice):** criterio rector, estrategia de producto, presupuesto, tabla de pasos (id,
   versión, estado `pendiente | en curso | aplicado`, commit, link a la spec), postergados y descartados.
2. **Specs por versión**, con el formato de la etapa 2 (objetivo, requerimientos por sub-paso, decisiones,
   archivos, tests, criterio de terminado, validación manual y medición):
   - `.docs/etapa-2-completion-links-semantic-tokens.md`:
     - corregir la fuente 4 de E2.1 (`as` por contexto);
     - agregar el anexo "Agregados 0.3.0" con P1.0 y P1.5–P1.8;
   - `.docs/paso-0.3.1-herencia.md`;
   - `.docs/paso-0.4.1-reglas-diagnostico.md`;
   - `.docs/paso-0.4.2-mcp.md`.
3. **`.docs/temas-version-siguiente.md`:** cada tema lleva una nota "→ plan, paso Px", "postergado" o
   "descartado".
4. **Plan de agentes (`Plan-Mejora-Agentes-Feline-Dragonfish.md`):**
   - Fase 4: nuevo punto 4.4, "Linter semántico de Asistente VFP Zoo" (detalle en "Postergados");
   - Fase 5: el agente revisor puede usar el MCP de la extensión (P4).
5. **Comando `.claude/commands/aplicar-paso.md`** (ya excluido del `.vsix` por `.vscodeignore`), con el
   procedimiento de la sección "Ejecución de cada sub-paso".
6. **Commit de la fase 0** en la rama `Ajustes`, solo si el usuario lo pide.

**Terminado cuando:** los links entre documentos resuelven, los archivos citados existen y ningún paso
confirmado tiene preguntas abiertas.

---

## Fase 1: versión 0.3.0, pendientes previos
| Id | Sub-paso | Notas |
|---|---|---|
| P1.0 | Trazas de tiempo por handler (`zoo.trace`: off/timing) en el log del servidor | Es la base para medir los presupuestos. Se hace en `lspHost.ts`, envolviendo cada handler |
| P1.1 | E2.1 completion sin punto, con `this.` | `as` por contexto: `define class … as` → clases del índice, generados (`state.generatedFiles`, `src/zoo/state.ts:67`) y `VFP_BASE_CLASSES` (`core/model.ts:155`), con completado de `of archivo.prg`; `local`/`lparameters`/`function … as` → primitivos (`core/parser/prgParser.ts:36`) y clases; `createobject("`/`newobject("` → clases. Filtro por prefijo en el servidor, `isIncomplete` y `completionItem/resolve` para el `NOTE` |
| P1.2 | E2.2 document links | Según la spec (incluye `DO`, `DO FORM` y `NEWOBJECT`) |
| P1.3 | E2.3 semantic tokens, encendidos por defecto (`zoo.semanticTokens.enabled`) | `/full`, `/range` y `/full/delta`. Usa la cache por versión de Document Highlight |
| P1.4 | E2.4 folding y selection range, sin `#region` | Reemplaza los `folding.markers` de zoo-tool-kit sin conflicto |
| P1.5 | `onEnterRules` para continuar `NOTE … ;` | Solo en `language-configuration.json` de esta extensión |
| P1.6 | `argTypeMismatch` con severidad `information` por defecto | Cambio de una línea, más README |
| P1.7 | Rename nivel 1: locales y parámetros dentro del método | `prepareRename` rechaza el resto y los métodos con `&`. Reutiliza la resolución de locales de `src/zoo/features/documentHighlight.ts` |
| P1.8 | Rename nivel 2: métodos y propiedades con tipo deducido | Reutiliza `src/zoo/features/references.ts`. Vista previa con `changeAnnotations`: los exactos van marcados; los heurísticos y los strings coincidentes, sin marcar. Avisa qué repos consumidores y VCX quedan afectados. Nunca edita `.app`, stubs, generados ni mocks. Las clases quedan afuera |

Orden: P1.0 primero (mide todo lo demás), P1.5 y P1.6 son chicos, y P1.7 va antes que P1.8.

## Fase 2: versión 0.3.1, herencia (V3)
| Id | Sub-paso | Notas |
|---|---|---|
| P2.1 | Completar overrides al escribir `function`/`procedure` | Métodos de toda la cadena que la hija no sobrescribe, incluidos padres VCX y stubs, con el padre directo primero. Inserta la firma (`lparameters`, `as`) con un `dodefault(...)` opcional. Usa `findInAncestors` (`core/index/symbolIndex.ts`) |
| P2.2 | Argumentos de `dodefault(` | Primera sugerencia: los parámetros de la hija, recortados a la cantidad del padre. La ayuda de parámetros ya muestra la firma del padre (`resolveCall`, `core/features/resolve.ts:373`) |
| P2.3 | Aviso "más argumentos que parámetros", solo en `dodefault()` | Pasar de más da error en tiempo de ejecución. Pasar de menos es válido (llega `.F.`) y no se avisa |
| P2.4 | Variable no declarada en cualquier asignación | Severidad `information` y setting propio. Sin falsos positivos en `public`, `private` heredado de quien llama, `&`, `store … to`, `m.` ni `this.x`. Quick fix: "Agregar a `local`". La supresión llega en P3 |
| P2.5 | Mensajes de diagnóstico con formato parejo | La tabla de códigos se completa en P3 |

## Fase 3: versión 0.4.1, reglas de diagnóstico (V4.1)
| Id | Sub-paso | Notas |
|---|---|---|
| P3.1 | Registro único de reglas | Código (se mantienen `D1`…`D5` y `N1`…`N6`; `argTypeMismatch` y las de P2 reciben un código corto), severidad por defecto, categoría y `codeDescription.href` al README. Todo pasa por `toLspDiagnostic` (`core/features/diagnostics.ts`) |
| P3.2 | `zoo.diagnostics.rules` (`off`/`hint`/`information`/`warning`/`error` por código) | Los booleanos actuales siguen una versión como alias, marcados como obsoletos. Esquema en `package.json` |
| P3.3 | Supresión en el código | `&& zoo-disable-next-line <código>` y `* zoo-disable <código>`, con el quick fix "Suprimir en esta línea" |
| P3.4 | Tags `Unnecessary` y `Deprecated` | Locales sin usar y llamadas a miembros `[Obsoleto]` |
| P3.5 | Comando "Analizar workspace" | Llena el panel de problemas sin abrir los archivos |
| P3.6 | Chequeo de tipo en asignaciones | Por ejemplo, una variable `as Character` que recibe un método `as Numeric`. Misma lógica que `core/features/argumentTypes.ts` |
| P3.7 | Test de consistencia | El registro, el `package.json` y la tabla del README coinciden |

## Fase 4: versión 0.4.2, MCP (V4.9) y cache única (V1.5)
| Id | Sub-paso | Notas |
|---|---|---|
| P4.1 | `serverInfo.version` desde `package.json` | Hoy está fija en `0.1.0` (`src/mcp/server.ts:229`) |
| P4.2 | Herramientas nuevas | `organic_find_references`, `organic_call_hierarchy`, `organic_diagnostics(archivo)`, `organic_type_at(archivo, línea, col)` y `organic_resolve_service(nombre)`. Reutilizan `references.ts`, `callHierarchy.ts`, el registro de P3 y el resolver, sobre `src/zoo/headless.ts` |
| P4.3 | Resources MCP | Convenciones (`developer.md`, reglas `NOTE`) |
| P4.4 | Una sola cache para la extensión y el MCP | Hoy están en `workspaceStorage` y en `%TEMP%\asistente-vfp-zoo`. Ubicación común, con bloqueo de escritura entre procesos |

---

## Ejecución de cada sub-paso (procedimiento de `/aplicar-paso <id>` o de "implementá el paso <id>")
1. **Preparar:**
   - leer `.docs/plan.md` y la spec del paso;
   - verificar que los pasos anteriores de la fase estén aplicados;
   - verificar que las ramas de los dos repos (`Asistente-vfp-zoo` y `../Asistente-vfp`) estén limpias o con
     cambios conocidos;
   - marcar el paso como `en curso`.
2. **Implementar:** solo lo que dice la spec. Si aparece una decisión no prevista, detenerse y preguntar.
3. **Tests:** cubrir los criterios de la spec en `test/zoo.test.ts` (fixtures en `test/fixtures/organic`) y,
   si toca el núcleo, en sus tests.
4. **Verificar:** `npm run typecheck`, `npm test` y `npm run build` en los dos repos. Todo en verde y sin
   regresiones.
5. **Medir:** con `zoo.trace`, contra el presupuesto, en Core y en Dragonfish. Si no lo cumple, se optimiza,
   se apaga por defecto o se consulta.
6. **Documentar:** README (funcionalidades, configuración, diagnósticos) y spec (lo que cambió).
7. **Cerrar:** marcar el paso como `aplicado` en `plan.md` y proponer el mensaje de commit. Se commitea solo si
   el usuario lo pide. Un sub-paso es un commit, en los dos repos si corresponde.

## Cierre de cada fase (versión)
1. Todos los sub-pasos de la fase están `aplicado`.
2. Validación manual de la spec en Organic.Core y en Organic.Dragonfish.
3. Versión en `package.json` (0.3.0, 0.3.1, 0.4.1, 0.4.2), `npm run package` y prueba del `.vsix` instalado.
4. Registro de hallazgos de la prueba en `.docs/hallazgos-pruebas.md`.
5. PR de la rama a `main` y merge, solo si el usuario lo pide.
6. La fase siguiente empieza recién con la anterior cerrada.

---

## Postergados (después de que el equipo pruebe la extensión)
- **V4.2 linter de consola:** paso 4.4 del pipeline de PR del plan de agentes (Azure DevOps, Infra):
  - modo advertencia, `--only-changed` en lugar de baseline y salida JSON hacia los threads de Azure;
  - el hook `PostToolUse` recibe los diagnósticos del archivo editado;
  - requisitos: Node, fuentes hermanas o `.symbols`, cache del índice entre ejecuciones y distribución de
    `dist/lint.js`.
- **V1.1–V1.4, resto del índice persistente:** hay que evaluar la frecuencia de worktrees y clones nuevos
  (los usan los agentes) y si los 27 s de la primera vez molestan.
- **C6, dueño de la configuración del lenguaje:** se decide al integrar en zoo-tool-kit. Datos relevados: las
  dos extensiones contribuyen `foxpro`, cada una con su gramática (`source.foxpro` / `source.foxpro.asistente`).
  zoo-tool-kit define `folding.markers` y esta extensión `indentationRules` y `wordPattern`. Hoy se
  complementan; en una misma clave gana la que carga última.
- V4.3 resto de reglas, V4.6 refactors, V4.7 formateo, V4.10 ingeniería (CI, `.vsix` fuera del repo,
  walkthrough).
- C7 (generados en Ctrl+T), H1 (prioridad de clases de test) y H5 (otras fuentes de tipo: propiedades
  tipadas, servicios, jerarquía).

## Descartados
- Renombrar clases.
- V4.8 Test Explorer: zoo-tool-kit ya ejecuta tests, con cobertura y exportación de resultados.

## Verificación del plan
- Fase 0: revisión del usuario de `plan.md` y de las specs antes de empezar la fase 1.
- Fases 1–4: cada sub-paso cumple los pasos 3 a 5 del procedimiento, y cada fase cumple su cierre.
