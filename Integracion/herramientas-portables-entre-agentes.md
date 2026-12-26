# Herramientas portables entre harnesses, lenguajes y modelos

**Investigado:** 25 de diciembre de 2026.

## Respuesta ejecutiva

Lo que aparece en la ventana **Agents** no lo “trae” cada modelo por sí solo. Lo gestiona el **harness**: la aplicación que inicia la sesión, carga instrucciones, Skills y plugins, conecta herramientas y controla permisos. El modelo elegido recibe parte de ese contexto o las herramientas disponibles a través del harness.

En VS Code, cambiar a un modelo Claude dentro de una sesión Copilot **no cambia al harness Claude**. Las herramientas, personalizaciones, permisos y límites siguen dependiendo del harness elegido ([documentación de VS Code](https://code.visualstudio.com/docs/agents/run/agent-harnesses)). Así que:

- No todos los modelos o clientes exponen todas estas funciones.
- Un mismo servidor o contenido puede reutilizarse entre clientes compatibles.
- Distintos modelos pueden responder de manera diferente aunque reciban el mismo contexto y las mismas herramientas.
- Cambiar solo el modelo no prueba que un plugin o hook sea compatible con otro harness.

## Qué se comparte y qué no

| Personalización | Qué es | Reutilización y límite importante |
|---|---|---|
| **Instructions** | Guía persistente del proyecto: arquitectura, estilo, librerías, comandos | El contenido Markdown suele poder compartirse. Los nombres/ubicaciones cambian según harness. VS Code documenta `AGENTS.md` como formato compartido por varios harnesses, pero hay que verificar qué archivos carga cada uno. |
| **Skills** | Instrucciones/recursos activables para un flujo especializado | [Agent Skills](https://agentskills.io/specification) define un formato abierto `SKILL.md`; se comparte entre clientes que lo soportan. Rutas, scripts, herramientas permitidas y campos opcionales pueden variar. |
| **MCP** | Protocolo para ofrecer herramientas/contexto desde servidores al host del agente | El mismo servidor MCP puede conectarse a varios hosts MCP compatibles. El host elige qué capacidades y herramientas comparte con el modelo. El soporte de funciones MCP, transporte, autorización y aprobaciones varía. |
| **Hooks** | Código que corre en eventos del ciclo de vida del agente | **Depende de la versión y el harness.** Agent Plugins 1.1 ya estandariza un componente portable de hooks; clientes anteriores o que no implementan esa versión requieren su propio formato/eventos. Hay que probar el evento y payload en el harness de destino. |
| **Plugins** | Paquete que agrupa varias personalizaciones | No es sinónimo de “funciona con todo modelo”. Hay formatos propios (por ejemplo, el plugin nativo de Claude Code) y un estándar abierto Agent Plugins para clientes que implementan la versión declarada. |
| **Custom agents, comandos, automatizaciones** | Roles, comandos de chat y plantillas/acciones de cada cliente | A menudo específicos del producto. Un plugin puede empaquetarlos mediante una extensión del cliente; los demás clientes pueden ignorar esa parte y aun cargar las capacidades portables. |

Las instrucciones y Skills **orientan** al modelo; no aseguran que las siga. MCP aporta operaciones ejecutables, pero no les da permisos mágicamente: el host decide cuándo y cómo exponerlas. El formato común tampoco garantiza que un modelo tenga la misma calidad, contexto, capacidad de tool-calling, costo o licencia que otro.

## Plugins: formato del producto y estándar interoperable

Un [plugin de Claude Code](https://code.claude.com/docs/en/plugins/overview) agrupa componentes para instalar y actualizar en Claude Code. Ese formato y su marketplace son la integración nativa de Claude Code; compartir algunas carpetas o archivos no convierte automáticamente todos sus hooks, comandos o agentes en funciones portables.

Además, existe **Agent Plugins**, una especificación abierta de paquetes. La versión **1.1.0** publicada define tres tipos de componente portable: Skills, configuración de servidores MCP y hooks ([especificación Agent Plugins 1.1](https://agent-plugins.org/specification)). Los clientes deben indicar explícitamente qué versión implementan y pueden ignorar componentes que no soporten; esto crea una base interoperable, no soporte universal de todo harness o modelo.

Hay una diferencia de versión que conviene tener presente: la [referencia de autoría de plugins de VS Code consultada](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference) documenta Agent Plugins **1.0**, donde Skills y MCP son los componentes portables y hooks aparecen como client-specific. Su [guía de hooks](https://code.visualstudio.com/docs/agent-customization/hooks) también describe implementaciones distintas para Copilot, Claude y Codex. Por ello no asumir que la versión de VS Code instalada ya ejecuta hooks Agent Plugins 1.1: comprobar la versión soportada y validar el comportamiento. En cambio, si un cliente anuncia conformidad con 1.1, usar el esquema 1.1 portable en lugar de su formato específico.

## ¿Qué es realmente multimodelo?

“Multimodelo” se usa para necesidades distintas:

1. **Seleccionar distintos modelos dentro de un mismo harness:** sujeta a proveedores, cuentas, plan, cuotas y capacidades del host.
2. **Conectar las mismas herramientas a hosts/modelos diferentes:** MCP permite desacoplar el servidor de herramientas; cada cliente debe soportar MCP y las capacidades usadas.
3. **Compartir procedimientos entre agentes:** Agent Skills ofrece un formato de instrucciones; los clientes compatibles los cargan y los modelos los siguen con distinta calidad.
4. **Coordinar agentes con runtimes/modelos diferentes:** A2A estandariza la comunicación agente-a-agente cuando cada servicio lo soporta.

Ni MCP ni un plugin común convierten un modelo API en local/gratuito, ni proporcionan credenciales, cuotas o licencias. El proveedor y el runtime gestionan esos aspectos.

## Un diseño compartido para varios stacks

Para Java/Spring Boot, Python, Node.js/TypeScript o C#/.NET no hacen falta copias de cada herramienta por lenguaje:

- Publicar una **Skill de dominio** para las convenciones, criterios de aceptación y procesos de trabajo comunes.
- Exponer por **MCP** operaciones con contratos claros; implementarlas en el lenguaje que convenga. El protocolo de la interfaz es independiente de si el servidor es Java, Python, TypeScript o C#.
- Usar un plugin **Agent Plugins** para instalar juntas las partes portables en clientes conformes. Agregar adaptadores bajo namespaces propios del cliente para agentes, comandos o automatizaciones que no sean comunes.
- Configurar **hooks** según la versión compatible; compartirlos solo si ambos lados soportan el mismo formato, eventos y perfiles.
- Mantener validación específica por repo: `mvn test`, `pytest`, scripts npm o `dotnet test` solo cuando sean los comandos reales del proyecto.

Esto coincide con las implementaciones publicadas: [Spring AI integra clientes/servidores MCP con starters de Spring Boot](https://docs.spring.io/spring-ai/reference/mcp/index.html); el [proyecto MCP](https://github.com/modelcontextprotocol) publica SDKs oficiales para Java, Python, TypeScript/JavaScript y C#/.NET; y GitHub/VS Code documentan el uso de Agent Skills en sus harnesses ([GitHub](https://docs.github.com/copilot/concepts/customizations/agent-skills), [VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills)).

## Recomendación para diseñar una herramienta general

```text
                AGENTS.md / Skill (conocimiento portable)
                                |
Modelo A <---> Harness A --- MCP server / API --- Harness B <---> Modelo B
                                |
                   Plugin para distribuir el conjunto
                   + adaptadores donde hagan falta
```

1. Mantener la lógica del servicio fuera de hooks/prompts; ofrecerla como API/MCP si corresponde.
2. Escribir el núcleo de instrucciones sin asumir un modelo y nombrar explícitamente sus requisitos (lenguaje, runtime, dependencias, scripts).
3. Empaquetar Skills/MCP/hooks según la versión estándar que los clientes soporten; tratar comandos y agentes específicos como adaptadores.
4. Verificar por separado: instalación, descubrimiento, activación de Skill, llamada MCP, permisos del hook y ejecución en el entorno correcto.
5. Añadir una variante por harness o modelo solo si una incompatibilidad o diferencia de comportamiento fue observada y documentada.

En el caso legado del repositorio, el contenido VFP/Organic podría ser una Skill y las consultas de clases un servidor MCP. La [nota existente sobre extensión VFP y plugin](../Estudio/plugin-de-agentes-y-marketplace.md) analiza el empaquetado específico de Claude Code; los principios de separación de responsabilidades aplican también a proyectos Java, Python, Node.js y C#.

## Seguridad y operación

Un plugin puede ejecutar código por medio de hooks o MCP. Revisar publicador, scripts, permisos, credenciales, ambiente y ruta de actualización antes de instalarlo. La [guía MCP de VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers) advierte que servidores locales pueden ejecutar código y acceder a servicios bajo los permisos del usuario; GitHub advierte que ciertas herramientas MCP configuradas para coding agent pueden invocarse autónomamente. No inferir un mecanismo de aprobación a partir del nombre del protocolo.

## Fuentes

- [VS Code — Choose an agent harness](https://code.visualstudio.com/docs/agents/run/agent-harnesses)
- [VS Code — Custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [VS Code — Agent Skills](https://code.visualstudio.com/docs/agent-customization/agent-skills)
- [VS Code — Agent plugins](https://code.visualstudio.com/docs/agent-customization/agent-plugins)
- [VS Code — Plugin authoring reference](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference)
- [Agent Plugins — Specification 1.1.0](https://agent-plugins.org/specification)
- [Agent Skills — Specification](https://agentskills.io/specification)
- [MCP — Specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28)
- [Spring AI — MCP](https://docs.spring.io/spring-ai/reference/mcp/index.html)
- [A2A — SDKs oficiales](https://a2a-protocol.org/latest/sdk/)
