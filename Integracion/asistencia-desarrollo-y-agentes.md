# Asistencia de desarrollo y agentes de código

- **Investigado:** 25 de diciembre de 2026.
- **Alcance:** prácticas aplicables a lenguajes y frameworks modernos; Visual FoxPro queda como caso heredado.

## Conclusión ejecutiva

El pair programming asistido por IA no quedó obsoleto cuando aparecieron los agentes. Se sumaron formas distintas de colaboración:

1. **Asistencia interactiva:** persona y agente trabajan en una conversación continua; el humano decide y revisa cada paso.
2. **Agente por tarea:** se delega una petición con límites y criterios; el agente explora, modifica y devuelve un diff, sesión o pull request para revisión.
3. **Automatización supervisada:** un flujo repetible ejecuta controles en respuesta a un evento o agenda, con permisos explícitos y salida auditable.

El lenguaje no determina por sí solo la experiencia. La organiza el **harness** (la aplicación que conecta modelo, contexto, herramientas, permisos y ciclo de vida). La calidad de ejecución depende además de que el agente tenga acceso correcto al repo, scripts, runtime, dependencias y pruebas. Un modelo puede editar código sin una extensión de lenguaje especializada, pero pierde diagnósticos y contexto estructurado; una extensión de lenguaje puede ayudar a la persona y al agente, pero no implementa por sí misma una tarea.

## Separar las piezas

| Pieza | Función | Ejemplos |
|---|---|---|
| Editor/extensión de lenguaje | Sintaxis, símbolos, navegación, diagnósticos, formato y UI | Java language tooling, Python analysis, TypeScript/JavaScript, C# tooling; en VFP, extensiones comunitarias/LSP |
| Harness o runtime de agente | Recibe la tarea, administra contexto, carga personalizaciones y expone herramientas/permisos | VS Code Copilot, Claude Code, Codex u otro agente |
| Modelo | Genera razonamiento y contenido dentro del contrato que le presenta el harness | Modelo local/open source o servicio propietario |
| Herramientas y contexto | Acciones y datos accesibles durante la tarea | Terminal, pruebas, API, servidor MCP, índice de código |
| Validación del proyecto | Decide si el cambio compila, pasa pruebas y cumple el comportamiento | `mvn test`, `pytest`, scripts `npm`, `dotnet test` u otro pipeline real del repo |

Elegir otro modelo dentro de un harness no cambia necesariamente el harness ni sus permisos. Un modelo seleccionado desde Copilot, por ejemplo, sigue usando la integración de Copilot salvo que se cambie de harness. Los nombres de herramientas y configuración del agente pueden variar aunque los modelos sean del mismo proveedor.

## El patrón se aplica a distintos stacks

Los estándares de agentes no exigen un lenguaje específico. El código, las herramientas de build y las instrucciones sí deben adaptarse al repo concreto.

| Stack | Contexto y validación que conviene proporcionar | Ejemplo de integración reutilizable |
|---|---|---|
| Java / Spring Boot | Convenciones de paquetes, versión de Java, Maven/Gradle, perfiles y tests de integración | Spring AI ofrece cliente/servidor MCP y starters para Spring Boot |
| Python | Versión e intérprete, entorno virtual, dependencias, comandos de test/lint y fixtures | SDK oficial MCP para Python; tools pueden envolver servicios o tareas Python existentes |
| Node.js / TypeScript | Versión del runtime, package manager, scripts de `package.json`, tipos y workspace/monorepo | SDK oficial MCP TypeScript/JavaScript; tool puede ejecutar el script real de test o build |
| C# / .NET | SDK target, solución/proyectos, configuración y `dotnet test` | SDK oficial MCP para C#/.NET y SDK A2A oficial |
| Visual FoxPro (caso legado) | Runtime/compiler disponible, código exportable, dialecto, framework/fábricas y pruebas realmente ejecutables | Extensión VFP para semántica de editor; MCP puede exponer un índice de código específico |

MCP ofrece SDKs oficiales para Java, Python, TypeScript/JavaScript y C#, entre otros; Spring AI integra el SDK Java con starters y anotaciones. A2A también publica SDKs oficiales para Python, Java, JavaScript y C#/.NET. Son ejemplos de que el protocolo opera entre servicios implementados en distintos lenguajes; no significa que un SDK de agente incluya automáticamente integración con el compilador, tests o framework de cada repo.

## Qué tiene que recibir un agente para ser útil

En cualquier stack, especificar:

- objetivo observable, alcance y archivos/componentes fuera de alcance;
- convenciones y arquitectura relevantes, en instrucciones del repo o una Skill;
- comandos reales de build/test/lint y sus precondiciones;
- herramientas externas que necesita, con esquemas y permisos mínimos;
- criterios para entregar el diff, reportar resultados y declarar validaciones que no pudo ejecutar.

El framework importa más que el mero nombre del lenguaje: una tarea Spring puede requerir contexto de transacciones o beans; una tarea Python puede depender del intérprete/venv; un monorepo Node puede tener comandos por paquete; una solución .NET puede necesitar target frameworks y servicios externos. Los datos de dominio, las reglas de arquitectura y el estado de los tests no se vuelven portables solo por cambiar de modelo.

## ¿El agente reemplaza el pair programming?

No. Delegar es útil cuando la petición puede expresarse como tarea verificable y el agente tiene un entorno de validación razonable. La interacción paso a paso suele ser mejor para requisitos ambiguos, exploración conjunta o diagnóstico con feedback frecuente. Las automatizaciones son útiles para tareas repetibles, pero necesitan límites de permisos, política de errores y revisión de sus salidas.

La [documentación de Copilot agents](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/kick-off-a-task) muestra el patrón de delegar desde un issue y recibir cambios para revisar. No es una regla de que toda edición deba ser remota, ni de que cualquier harness funcione igual.

## Caso particular: Visual FoxPro

Visual FoxPro 9.0 tuvo fin de soporte extendido de Microsoft el **14 de enero de 2015** ([ciclo de vida oficial](https://learn.microsoft.com/en-us/lifecycle/products/microsoft-visual-foxpro-90)). Eso no impide que los sistemas sigan funcionando ni que terceros mantengan extensiones.

Las extensiones VFP disponibles documentan capacidades de editor, como navegación, diagnósticos, referencias, completion o refactorización; no necesariamente son agentes de conversación o pair programming. La experiencia de asistencia suele venir de una herramienta general de IDE/terminal, que puede aprovechar (o no) la semántica VFP que aporta el editor.

En VFP pesan especialmente el runtime antiguo, código dinámico, fábricas de objetos, formularios/artefactos no siempre editables como texto y disponibilidad de compilador/tests. Por eso el mismo patrón general aplica, pero hay que aportar contexto VFP y no declarar validado un cambio si el runtime o la batería de pruebas no estaba disponible.

Documentación específica del repositorio: [especificación de navegación VFP en VS Code](../docs/especificacion-extension-vscode-navegacion-vfp.md), [pedido de Go to Type Definition para Asistente VFP Zoo](../extensiones/pedido-asistente-vfp-zoo-type-definition.md) y [análisis sobre la extensión y plugins](../Estudio/plugin-de-agentes-y-marketplace.md).

## Recomendación

Conservar extensiones de lenguaje para lo que hacen de manera determinista; construir capacidades y conocimiento reutilizables fuera de un proveedor único cuando tenga sentido; y dejar la selección de modelo/harness, permisos y UI en cada host. Ver [herramientas portables entre agentes](herramientas-portables-entre-agentes.md) y [protocolos multiagente](interop-multiagente-y-modelos.md).

## Fuentes

- [VS Code — Choose an agent harness](https://code.visualstudio.com/docs/agents/run/agent-harnesses)
- [GitHub — Kick off a task with Copilot agents](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/kick-off-a-task)
- [Spring AI — MCP](https://docs.spring.io/spring-ai/reference/mcp/index.html)
- [MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk), [Python SDK](https://github.com/modelcontextprotocol/python-sdk), [TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk), [C# SDK](https://github.com/modelcontextprotocol/csharp-sdk)
- [A2A — SDKs oficiales](https://a2a-protocol.org/latest/sdk/)
- [Microsoft — Visual FoxPro 9.0 Lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/microsoft-visual-foxpro-90)
