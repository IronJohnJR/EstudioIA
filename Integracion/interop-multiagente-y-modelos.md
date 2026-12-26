# Interoperabilidad multiagente y modelos heterogéneos en distintos stacks

**Investigado:** 25 de diciembre de 2026.

## Conclusión ejecutiva

Sí, existe un protocolo abierto diseñado para que agentes independientes se descubran, intercambien mensajes y deleguen tareas: **Agent2Agent (A2A)**. La versión más reciente publicada que muestra la especificación consultada es la **1.0.0**. El estándar no requiere que los agentes usen el mismo framework ni el mismo modelo. Por ello puede haber un agente basado en un modelo propietario y otro en un modelo open source o local, siempre que cada runtime resuelva su propia inferencia y ambos extremos implementen una interfaz A2A compatible.

No confundirlo con **MCP**:

- **A2A:** un agente habla con otro agente, le encarga trabajo, recibe estado y resultados.
- **MCP:** una aplicación/agente habla con una herramienta o fuente de contexto.

No se necesita inventar un protocolo propio para una colaboración entre agentes remotos si A2A encaja y los SDKs/harnesses elegidos lo implementan. Sí se necesita una **capa de orquestación** que determine quién hace qué, cómo se compone el resultado y qué acciones requieren aprobación. A2A normaliza la comunicación; no decide el plan del sistema.

## Qué aporta A2A

La [especificación de A2A](https://a2a-protocol.org/latest/specification/) describe un protocolo para agentes independientes y potencialmente opacos. Entre sus conceptos están:

- **Agent Card:** documento de descubrimiento con identidad, capacidades/habilidades, endpoint y requisitos de interacción/autenticación.
- **Messages y Parts:** intercambio de texto, referencias a archivos y datos estructurados.
- **Tasks y Artifacts:** trabajo con identificador/estado y resultados asociados.
- **Interacciones síncronas o asíncronas:** request/response, streaming y notificaciones, según la implementación.
- **Bindings:** operaciones descritas en el modelo canónico que pueden mapearse a JSON-RPC, gRPC o HTTP/REST.

El [proyecto A2A de la Linux Foundation](https://github.com/a2aproject/A2A) declara como objetivo conectar agentes creados con frameworks y por proveedores diferentes. La Linux Foundation anunció el proyecto como estándar abierto en [junio de 2025](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents). Además, la comunidad de Linux Foundation AI & Data informó que **ACP se unió a A2A** en 2025, lo que reduce la necesidad de tratar ACP como un estándar paralelo para este diseño ([anuncio de integración](https://lfaidata.foundation/communityblog/2025/08/29/acp-joins-forces-with-a2a-under-the-linux-foundations-lf-ai-data/)).

El estado “estándar abierto” no significa que cualquier producto ya implemente cualquier versión, binding o extensión. Verificar SDKs, límites, autenticación y compatibilidad de versión para cada par cliente/servidor.

## Independencia del lenguaje y framework

A2A define el contrato de comunicación entre servicios; el lenguaje concreto se usa para implementar cada agente y su cliente/servidor A2A. El proyecto mantiene SDKs oficiales para **Python, Java, JavaScript, C#/.NET, Go y Rust**, además de ejemplos multi-lenguaje ([catálogo de SDKs A2A](https://a2a-protocol.org/latest/sdk/)). Para MCP hay SDKs oficiales de Java, Python, TypeScript/JavaScript y C#; [Spring AI](https://docs.spring.io/spring-ai/reference/mcp/index.html) integra cliente y servidor MCP con starters de Spring Boot.

Por ejemplo, un coordinador Java/Spring Boot puede enviar por A2A una tarea a un agente Python y otra a un agente Node.js; un agente de revisión C# puede devolver hallazgos estructurados. Cada uno puede usar su propio modelo y sus propias herramientas MCP. Los SDKs evitan reimplementar el protocolo de transporte, pero no eliminan los adaptadores de framework, la autenticación ni los contratos de entrada y salida de cada negocio.

En un mismo producto, los agentes incluso pueden residir en un monorepo y tener librerías compartidas; eso no requiere A2A si se comunican dentro de una sola aplicación. A2A adquiere valor cuando interesa un límite de servicio/interoperabilidad entre procesos, equipos o proveedores.

## A2A no reemplaza MCP

| Pregunta | Protocolo apropiado |
|---|---|
| “¿Qué herramientas puede usar este agente para consultar el índice del proyecto?” | MCP |
| “¿Puede el agente de análisis delegar la revisión de seguridad a otro agente?” | A2A |
| “¿Cómo se distribuyen reglas de código y pasos de validación?” | Agent Skills/instrucciones |
| “¿Quién divide la tarea y combina los resultados?” | Orquestador de la aplicación; no lo resuelve por sí solo MCP ni A2A |

El proyecto A2A describe a ambos estándares como complementarios: MCP conecta agentes con herramientas, mientras A2A conecta agentes entre sí. Un agente remoto podría, internamente, usar MCP para sus propias herramientas; el otro agente no necesita conocer cuáles son esas herramientas ni el modelo que las controla.

**Matiz de versión:** la especificación MCP 2026-07-28 incluye una extensión opcional de Tasks para operaciones de herramienta de larga duración, con polling y manejo durable. Eso amplía la ejecución asíncrona cliente-servidor, pero no convierte MCP en un protocolo de descubrimiento y delegación entre agentes independientes; para esa frontera A2A sigue siendo la abstracción pertinente.

## Cómo combinar modelos propietarios, open source, pagos y gratuitos

Una arquitectura típica puede verse así:

```text
Persona / aplicación
        |
   Orquestador (descompone, asigna, verifica y reúne)
        |
        +-- A2A --> Agente A (proveedor de modelo 1; skills/herramientas propias)
        |
        +-- A2A --> Agente B (modelo local/open source; herramientas propias)
        |
        +-- A2A --> Agente C (API de proveedor 2; herramientas propias)

Cada agente puede conectar herramientas/contexto locales o remotos mediante MCP.
```

La independencia está en la frontera de servicio: cada agente gestiona su modelo, prompts, herramientas, almacenamiento y política interna. A2A transmite la tarea y los resultados que las partes han decidido compartir; no exige exportar pesos, chain-of-thought ni memoria privada.

Para que la combinación funcione, acordar y probar:

1. **Contrato de tarea:** objetivo, contexto mínimo, esquema del resultado, errores y condiciones de finalización.
2. **Autenticación/autorización:** identidad del cliente, scopes y permisos mínimos por agente.
3. **Contenido:** tipos de archivo/datos aceptados, límites de tamaño, tratamiento de datos sensibles y referencias a artefactos.
4. **Operación:** timeouts, cancelación, reintentos, idempotencia, correlación/trace IDs y límites de concurrencia.
5. **Costo y capacidad:** cuotas, latencia, disponibilidad, licencias y coste local de cómputo o servicio. Ningún protocolo vuelve “gratis” una inferencia ni homogeneiza los planes de los proveedores.
6. **Calidad:** pruebas con tareas de referencia para medir si los resultados de cada modelo son válidos para su rol. Que el JSON y el transporte sean compatibles no hace equivalentes sus respuestas.

Un agente basado en un modelo local no obtiene automáticamente capacidad de inferencia por implementar A2A: su servicio necesita tener el modelo/runtime instalado o accesible y manejar su propia capacidad de ejecución. De igual forma, un agente API-based requiere credenciales, cuotas y conectividad autorizadas.

## ¿Cuándo implementar algo propio?

| Situación | Recomendación |
|---|---|
| Varios roles dentro de un mismo proceso y bajo un solo equipo | Orquestador interno con contratos tipados/JSON; no agregar un protocolo de red sin necesidad |
| Agentes en servicios, frameworks o equipos diferentes, con discovery, tareas largas o streaming | Evaluar A2A antes de diseñar transporte y ciclo de vida propios |
| El agente necesita operar herramientas y datos compartidos | MCP para esas capacidades; A2A para la delegación entre agentes |
| Un proveedor todavía no soporta el protocolo elegido | Adaptador en el límite del servicio o protocolo propio pequeño y versionado; documentar la migración |
| El flujo requiere garantías de negocio, aprobación o transacciones | Implementarlas en el orquestador/servicio; no delegarlas a la semántica del protocolo |

Implementar un protocolo ad hoc puede ser razonable para una prueba local, pero si el contrato crece (descubrimiento, estado de tareas, errores, cancelación, artefactos, streaming, autenticación), se empieza a reconstruir lo que un estándar ya aborda. A la inversa, introducir A2A en una función interna simple puede agregar despliegue, contratos de red y operación innecesarios.

## Aplicación en proyectos modernos

Para un sistema multiagente repartido entre lenguajes:

- El **orquestador** divide la petición, conserva el estado de alto nivel, asigna tareas y valida qué resultados integrar.
- Los **agentes especialistas** pueden vivir en servicios Java/Spring Boot, Python, Node.js o C#/.NET y seleccionar modelos distintos (API propietaria, servicio local o modelo open source).
- **A2A** conecta los agentes que se publican como servicios independientes; su Agent Card anuncia capacidades y endpoint, y sus Tasks/Artifacts informan progreso y resultado.
- **MCP** conecta cada agente con las herramientas/contexto que necesite, por ejemplo repositorios, CI, bases de datos o documentación. No hace falta que cada agente comparta sus herramientas internas con los demás.
- **Skills e instrucciones** capturan prácticas portables del equipo; los scripts de build/test y detalles del framework quedan específicos a cada repo.

Un flujo de ejemplo podría asignar análisis de un issue a un agente Python, implementación a un agente Java y revisión a otro modelo/harness. No se debe compartir una credencial única entre ellos por comodidad: cada servicio necesita credenciales, scopes, límites y registro de uso propios. El formato de protocolo tampoco hace equivalentes sus modelos ni sus resultados.

## Caso particular: Visual FoxPro

Para herramientas VFP/Organic:

- El **agente principal** interpreta la petición y la divide; el orquestador mantiene permisos, límites y aprobación.
- Un **agente VFP** puede usar su propio modelo y Skill de dominio. MCP puede darle acceso limitado a búsqueda de clases, jerarquías, documentación y diagnósticos.
- Un **agente de revisión** (modelo/proveedor distinto si se desea) recibe el diff y criterios de aceptación; A2A es apropiado si se ejecuta como servicio independiente.
- El orquestador requiere cambios validados en runtime/tests y una revisión humana para operaciones o reglas de negocio sensibles.

En un primer paso, no hace falta separar cada rol en un microservicio A2A. Comenzar con una sola aplicación/orquestador, mantener las interfaces de tarea limpias y adoptar MCP para capacidades reutilizables. Añadir A2A cuando realmente se necesite cruzar límites entre procesos, proveedores o equipos. El mismo criterio aplica en Java, Python, Node.js y C#.

## Fuentes

- [A2A — Specification](https://a2a-protocol.org/latest/specification/)
- [A2A — SDKs oficiales](https://a2a-protocol.org/latest/sdk/)
- [A2A — Project repository and SDKs](https://github.com/a2aproject/A2A)
- [Linux Foundation — A2A project launch](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents)
- [LF AI & Data — ACP joins forces with A2A](https://lfaidata.foundation/communityblog/2025/08/29/acp-joins-forces-with-a2a-under-the-linux-foundations-lf-ai-data/)
- [MCP — Specification](https://modelcontextprotocol.io/specification/2026-07-28)
- [Spring AI — MCP](https://docs.spring.io/spring-ai/reference/mcp/index.html)
