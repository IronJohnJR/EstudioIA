# Integración de agentes IA: herramientas, lenguajes y protocolos

- **Estado:** análisis documental; no implica implementar ni adoptar una herramienta.
- **Investigado:** 25 de diciembre de 2026.
- **Alcance:** agentes de desarrollo en Java/Spring Boot, Python, Node.js/TypeScript y C#/.NET, además de Visual FoxPro como caso heredado.

## Resumen ejecutivo

1. **Las funciones de Agents pertenecen al harness, no al modelo en solitario.** El harness seleccionado carga instrucciones, Skills, plugins, hooks y MCP y decide permisos. Cambiar el modelo dentro del mismo harness no cambia automáticamente sus herramientas ni personalizaciones.
2. **No es necesario mantener una copia por modelo.** Se pueden compartir instrucciones, Agent Skills y servidores MCP entre clientes compatibles. Agent Plugins **1.1.0** define un paquete portátil para Skills, MCP y hooks; hay que verificar qué versión y componentes implementa el cliente. En la documentación de VS Code consultada todavía se describe Agent Plugins 1.0 y hooks específicos del cliente, por lo que la compatibilidad con hooks 1.1 no debe suponerse.
3. **Los estándares no dependen de un lenguaje concreto.** MCP ofrece interfaces de herramientas/contexto y A2A comunicación entre agentes; ambos tienen SDKs para varios lenguajes. La interoperabilidad no elimina adaptadores de framework, configuración, credenciales, permisos ni pruebas.
4. **A2A complementa a MCP y no reemplaza al orquestador.** A2A puede delegar tareas entre servicios con runtimes/modelos diferentes; la aplicación principal decide la planificación, permisos, composición y aprobación del resultado.
5. **Pair programming y agentes por tarea coexisten.** En stacks modernos y legacy se necesitan las mismas prácticas de alcance verificable, comandos de test/build y revisión humana, ajustadas al runtime y herramientas reales del repositorio.

## Documentos

- [Asistencia de desarrollo y agentes](asistencia-desarrollo-y-agentes.md): pair programming, agentes por tarea, harnesses, validación y ejemplos multi-lenguaje; VFP como caso heredado.
- [Herramientas portables entre agentes](herramientas-portables-entre-agentes.md): respuesta sobre la ventana Agents, diferencias entre modelo/harness, plugins, Skills, instructions, hooks, MCP y formatos compartidos.
- [Interoperabilidad multiagente y modelos heterogéneos](interop-multiagente-y-modelos.md): A2A, MCP, arquitecturas en distintos lenguajes, modelos y casos donde una integración propia es suficiente.

## Material relacionado del repositorio

- [La extensión frente a un plugin de agentes](../Estudio/plugin-de-agentes-y-marketplace.md) analiza la distribución de plugins Claude y la extensión VS Code del asistente VFP Zoo.
- [Especificación de navegación VFP en VS Code](../docs/especificacion-extension-vscode-navegacion-vfp.md) describe capacidades y límites de lenguaje/editor para código Organic.
- [Pedido de Go to Type Definition para Asistente VFP Zoo](../extensiones/pedido-asistente-vfp-zoo-type-definition.md) documenta necesidades de inferencia y navegación del caso VFP.

## Guía de lectura y vigencia

Las afirmaciones de protocolos y productos enlazan a sus especificaciones/documentación primaria consultadas en la fecha indicada. La compatibilidad real depende de la versión del **cliente/harness**, no solo de que exista un estándar. Revisar versión del protocolo, tipos de componente, transporte, autenticación, permisos y disponibilidad de scripts en el entorno de ejecución antes de reutilizar una integración. Los ejemplos por lenguaje son ilustrativos, no una evaluación comparativa de frameworks.
