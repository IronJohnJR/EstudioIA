# Compartir conocimiento con agentes de IA en los puestos de desarrollo

Documento de análisis de arquitectura: cómo distribuir información y contexto organizacional (specs, runbooks, historial de tests, decisiones de arquitectura, etc.) a los agentes de IA que usa cada desarrollador, evaluando RAG y sus alternativas.

## 1. ¿Es viable con RAG?

Sí. RAG (*Retrieval-Augmented Generation*) es el patrón estándar para este problema: en vez de que el conocimiento viva "adentro" del modelo (entrenamiento) o se pegue a mano en cada prompt, se guarda en un repositorio externo consultable, y el agente busca ahí lo relevante en el momento de responder.

También es viable como **servicio centralizado en la red**: no hace falta que cada desarrollador tenga su propia copia de la base vectorial. De hecho es preferible centralizarla — todos consultan la misma fuente de verdad y se actualiza en un solo lugar.

## 2. Arquitectura propuesta

```
Desarrollador 1 ──┐
Desarrollador 2 ──┼──> Servicio RAG (API HTTP / MCP) ──> Vector DB ──> Documentos fuente
Desarrollador 3 ──┘         │
                          Embedding model
```

### Componentes

1. **Fuente de conocimiento**: código, specs (ej. las de OpenSpec), documentación interna, wikis, runbooks, ADRs (Architecture Decision Records), reportes históricos (ej. análisis de fallos de test).
2. **Pipeline de ingesta**: chunking de documentos + generación de embeddings + carga a la base vectorial. Se corre una vez al inicio y luego de forma incremental (webhook en cada commit/merge, o cron periódico).
3. **Base de datos vectorial** (servidor central, no local por desarrollador): guarda los embeddings + metadata para búsqueda semántica.
4. **Servicio de consulta**: una API (HTTP REST o servidor MCP) que cada agente llama para hacer `retrieve(query)` y recibir los chunks relevantes.
5. **Agente de cada desarrollador** (Claude Code, Cursor, etc.): llama a ese servicio como una tool/MCP para traer contexto antes de responder.

### Por qué MCP es el camino natural para exponerlo

En vez de que cada desarrollador arme su propia integración HTTP, conviene envolver el servicio de retrieval en un **servidor MCP (Model Context Protocol)**:

- Se despliega **una sola vez** en la red interna.
- Cada desarrollador conecta su agente (Claude Code, Claude Desktop, IDE) al mismo servidor MCP.
- El agente llama a una tool tipo `search_knowledge_base(query)`; el servidor hace el embedding de la query, busca en la base vectorial y devuelve los chunks con metadata (fuente, fecha, link).
- Existen referencias públicas de servidores MCP con RAG (ej. en el repositorio `modelcontextprotocol/servers`) o se puede construir uno a medida con el SDK de MCP (Python/TypeScript).
- Centraliza control de acceso, logging y versión del conocimiento — evita que cada persona reinvente la integración.

## 3. Opciones de base de datos vectorial (self-hosted)

| Opción | Notas |
|---|---|
| **Qdrant** | Liviano, fácil de correr en Docker, buena performance, filtros por metadata potentes. Muy popular para self-hosting. |
| **Weaviate** | Más "batteries included" (módulos de embeddings integrados, GraphQL), algo más pesado de operar. |
| **Milvus** | Pensado para escala grande, más complejo de operar. |
| **pgvector** (extensión de PostgreSQL) | Si ya hay Postgres corriendo, es la opción de menor fricción operativa: se suma una tabla con embeddings y se consulta con SQL normal. |
| **Chroma** | Muy simple, bueno para prototipos; con muchos usuarios concurrentes en producción puede quedar corto. |

Para un equipo de desarrollo interno, **Qdrant** o **pgvector** (si ya usan Postgres) suelen ser el mejor punto de partida por su bajo costo operativo y buena documentación.

## 4. Alternativas a RAG con base vectorial

| Alternativa | Descripción | Cuándo tiene sentido |
|---|---|---|
| **Búsqueda léxica / full-text (BM25)** | Elasticsearch, OpenSearch, o incluso `ripgrep`/`grep` sobre un repo de docs. Sin embeddings ni GPU. | Cuando el vocabulario es predecible y exacto (nombres de tests, clases, funciones, IDs de tickets). |
| **Archivos versionados en el repo** | Un directorio de conocimiento (`docs/`, `AGENTS.md`, `CLAUDE.md`, specs de OpenSpec) que el agente lee directo del filesystem/repo clonado. | Documentación relativamente chica, que cambia junto con el código y no necesita búsqueda difusa. |
| **Knowledge Graph** (ej. Neo4j) | Modela relaciones explícitas entre entidades ("este test cubre este módulo", "esta clase depende de esta otra"). | Cuando las preguntas son relacionales/estructurales más que semánticas. Se puede combinar con RAG (graph-RAG). |
| **Contexto pre-armado / snapshot estático** | Generar periódicamente un resumen o índice (ej. un `CONTEXT.md` autogenerado) y distribuirlo como archivo estático que el agente carga al iniciar. | Conocimiento que cambia poco y entra cómodo en la ventana de contexto del modelo. |
| **RAG propio del IDE/plataforma** | Sourcegraph Cody, GitHub Copilot Workspace, indexing propio de Cursor: hacen RAG sobre el código del repo local. | Cuando el objetivo es solo código y no conocimiento organizacional (runbooks, decisiones, históricos). |

## 5. Comparación: RAG (vector DB) vs. alternativas

| Criterio | RAG con vector DB | Búsqueda léxica (BM25) | Archivos versionados en repo | Knowledge Graph | Snapshot estático |
|---|---|---|---|---|---|
| **Búsqueda semántica** (entiende sinónimos, paráfrasis) | ✅ Sí, es su fortaleza principal | ❌ No, solo coincidencia de términos | ❌ No (depende de que el agente lea todo) | ⚠️ Limitada, salvo que se combine con embeddings | ❌ No hay búsqueda, es todo o nada |
| **Precisión con términos exactos** (nombres de clases, IDs, tests) | ⚠️ Puede fallar si el embedding no captura bien términos técnicos exactos | ✅ Excelente, es su punto fuerte | ✅ Excelente si el agente puede grep-ear | ✅ Excelente para relaciones exactas | ✅ Si está en el snapshot |
| **Costo de infraestructura** | 🔴 Alto: servidor vectorial, pipeline de embeddings, mantenimiento continuo | 🟡 Medio: servidor de búsqueda, pero sin GPU/embeddings | 🟢 Bajo/nulo: usa el repo existente | 🔴 Alto: modelado de grafo + mantenimiento de relaciones | 🟢 Bajo: solo generación periódica de un archivo |
| **Escalabilidad a grandes volúmenes** | ✅ Buena (miles a millones de documentos) | ✅ Buena | ❌ Limitada (contexto del modelo, tiempo de lectura) | ✅ Buena para relaciones, no para texto libre masivo | ❌ Limitada (todo debe caber en el contexto) |
| **Actualización del conocimiento** | 🟡 Requiere pipeline de ingesta incremental (webhooks/cron) | 🟡 Requiere reindexado, pero más simple | ✅ Inmediata (es el mismo commit) | 🟡 Requiere actualizar el grafo | 🟡 Requiere regenerar el snapshot |
| **Complejidad de operación** | 🔴 Alta (vector DB, modelo de embeddings, monitoreo) | 🟡 Media | 🟢 Baja | 🔴 Alta | 🟢 Baja |
| **Calidad con preguntas ambiguas/naturales** | ✅ Muy buena ("¿por qué falla habitualmente este módulo?") | ❌ Débil si no hay coincidencia léxica | ⚠️ Depende de qué tan bien indexado esté para el agente | ⚠️ Buena solo si la pregunta calza con la estructura del grafo | ❌ Débil, no hay ranking de relevancia |
| **Preguntas relacionales/estructurales** ("¿qué tests cubren X?") | ⚠️ Mediocre, no modela relaciones explícitas | ❌ Débil | ❌ Débil | ✅ Excelente, es su fortaleza | ❌ Débil |
| **Time-to-value inicial** | 🔴 Lento (hay que levantar infraestructura antes de ver resultados) | 🟡 Medio | 🟢 Inmediato | 🔴 Lento (modelado de grafo lleva tiempo) | 🟢 Rápido |
| **Punto único de fallo / dependencia de red** | ⚠️ Sí, requiere que el servicio esté disponible | ⚠️ Sí | ✅ No, funciona local/offline | ⚠️ Sí | ✅ No, una vez distribuido el archivo |

### Lectura rápida de la tabla

- **RAG con vector DB** gana cuando el volumen de conocimiento es grande, cambia seguido, y las preguntas son en lenguaje natural con muchas formas de decir lo mismo. Es la opción de mayor inversión inicial pero la que mejor escala en variedad de consultas.
- **Búsqueda léxica** es la alternativa de menor costo cuando gran parte de las consultas son sobre términos técnicos exactos (como pasa con nombres de tests o clases en el análisis de logs que hicimos antes).
- **Archivos versionados** (lo que ya usan con OpenSpec) es imbatible en simplicidad mientras el volumen de documentación se mantenga chico y viva junto al código.
- **Knowledge Graph** es la única alternativa que responde bien preguntas relacionales/estructurales; rara vez conviene como reemplazo total de RAG, sino como complemento (graph-RAG).
- **Snapshot estático** es la opción "quick win": cero infraestructura, pero se degrada rápido si el conocimiento crece o cambia seguido.

## 6. Recomendación para este caso

Dado que el equipo ya trabaja con **OpenSpec** (specs versionadas) y genera **reportes de análisis histórico de tests**, conviene una arquitectura combinada, no todo-o-nada:

| Tipo de conocimiento | Enfoque recomendado | Por qué |
|---|---|---|
| Specs y documentación de arquitectura (`openspec/specs`, `project.md`) | Archivos versionados (ya cubierto por OpenSpec) | Cambia junto con el código, volumen manejable, no necesita búsqueda difusa |
| Conocimiento histórico/operacional (postmortems, causas de fallos recurrentes, runbooks, reportes de test como los analizados) | RAG (Qdrant o pgvector) + servidor MCP | Crece con el tiempo, se consulta en lenguaje natural, se beneficia de búsqueda semántica |
| Nombres exactos de tests/clases/módulos dentro de ese conocimiento histórico | Complementar el RAG con filtros de metadata o búsqueda léxica híbrida | Los embeddings solos no siempre captan bien identificadores técnicos exactos |

### Camino sugerido para arrancar

1. Empezar simple: **pgvector si ya usan Postgres** (evita levantar infraestructura nueva).
2. Servidor **MCP delgado** encima, con una sola tool de búsqueda (`search_knowledge_base`).
3. **Ingesta incremental** disparada por CI/CD: cuando se genera un nuevo reporte, se mergea documentación, o se archiva un cambio de OpenSpec (`openspec archive`), se dispara la re-indexación de ese contenido.
4. Evaluar más adelante si conviene sumar búsqueda híbrida (semántica + léxica) para los casos de nombres técnicos exactos.

## Referencias

- Model Context Protocol: https://modelcontextprotocol.io/
- Qdrant: https://qdrant.tech/
- pgvector: https://github.com/pgvector/pgvector
- Weaviate: https://weaviate.io/
- Documento previo del proyecto: `openspec-setup.md` (inicialización de OpenSpec)
