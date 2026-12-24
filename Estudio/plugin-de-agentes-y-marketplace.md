# La extensión frente a un plugin de agentes, y cómo llegar al marketplace

Estado: **análisis, sin implementar.** Fecha: 22/12/2026.

Contexto: el equipo va a habilitar un **marketplace interno de plugins de Claude Code**, para dejar de
duplicar en cada repo los markdown de agentes (`CLAUDE.md`, comandos, convenciones). La pregunta es si el
Asistente VFP Zoo podría ser un plugin, qué conviene en cada formato, y hasta dónde se puede avanzar antes
de que el marketplace interno exista.

## Recomendación

**Convivencia, con la frontera donde ya está:** la extensión mantiene todo lo que es editor; un plugin
distribuye el servidor MCP, los comandos y las convenciones. No hay que mover código: alcanza con empaquetar
distinto algo que ya existe.

Y **no hay que esperar al marketplace interno para empezar**: un repo git con un `marketplace.json` ya es un
marketplace. Se arranca local, se valida, y cuando la empresa defina el oficial se mueve cambiando el origen.
Los plugins no cambian.

## Por qué la extensión no "se convierte" en plugin

Son dos formatos para dos públicos distintos.

| | Extensión VS Code | Plugin de Claude Code |
|---|---|---|
| Para quién | Personas escribiendo en el editor | Agentes, y las personas que los usan |
| Qué distribuye | UI: hover, F12, diagnósticos, CodeLens, semantic tokens | Comandos, skills, agentes, hooks y servidores MCP |
| Dónde corre | Dentro de VS Code | Donde corra Claude Code: terminal, IDE, cloud |
| Instalación | `.vsix` o marketplace de VS Code | `/plugin install <nombre>@<marketplace>` |
| Estado del índice | En memoria, vive mientras dure la sesión del editor | Por invocación del servidor MCP |

El grueso del asistente —el servidor LSP, el hover con `NOTE`, Go to Definition, los diagnósticos N1–N6 y
D3–D5, los inlay hints, los semantic tokens— **solo tiene sentido dentro de un editor**. Un plugin de Claude
Code no tiene dónde dibujar eso. Ese pedazo se queda como extensión.

### Ventajas de cada formato

- **La extensión gana en** latencia (el índice vive en memoria y responde en milisegundos), integración real
  con el editor, y en que sirve a quien no usa agentes.
- **El plugin gana en** distribución y versionado centralizados, en que funciona fuera del editor (terminal,
  CI, cloud), y en que es el único formato que alcanza a los agentes.

## Qué de esta extensión encaja como plugin

### 1. El servidor MCP (ya existe)

`src/mcp/server.ts` → `dist/mcp.js`, con `organic_resolve_factory`, `organic_class_hierarchy`,
`organic_find_overrides`, `organic_get_doc` y `organic_find_class`.

Hoy se distribuye con el comando **Copiar configuración del servidor MCP**, que deja el JSON en el
portapapeles para que cada uno lo pegue a mano. Un plugin declara sus servidores MCP y al instalarlo quedan
configurados solos: se termina el copiar y pegar y las versiones desparejas entre máquinas.

Es el candidato más claro y el de mayor rendimiento inmediato.

### 2. Los comandos del plan

`/aplicar-paso` (hoy en `.claude/commands/aplicar-paso.md` de este repo) es exactamente el tipo de markdown
que se duplica. Como parte de un plugin lo tiene todo el equipo, en una sola versión.

### 3. Las convenciones, como skill

El formato `NOTE` y sus categorías, las reglas de diagnóstico (N1–N6, D3–D5, `argTypeMismatch`), qué cuenta
como archivo de test, cómo se resuelven las fábricas por producto. Hoy eso vive en el README y dentro de la
lógica de la extensión: el agente puede **leerlo** si se lo das, pero no lo aplica solo.

Como skill, el agente escribe VFP respetando las convenciones desde el principio, en vez de que la extensión
se las marque después. Es el salto cualitativo más grande de los tres, y el que más trabajo pide.

### Lo que no conviene mover

Nada del servidor LSP ni de la UI del editor. Tampoco la gramática TextMate ni la configuración del lenguaje
(eso además tiene su propia discusión abierta: C6 en [plan.md](plan.md)).

## Hasta dónde se puede avanzar hoy

### Etapa 1: plugin en una carpeta local (se puede hacer ya)

Un marketplace es un directorio —local o un repo git— con un `.claude-plugin/marketplace.json` que declara
`name`, `owner` y la lista de `plugins`. Cada plugin tiene su propio `.claude-plugin/plugin.json`, y sus
componentes (`commands/`, `skills/`, `agents/`, `hooks/`) cuelgan de la raíz del plugin, **no** de dentro de
`.claude-plugin/`.

Se agrega con `/plugin marketplace add ./ruta-local` y se instala con `/plugin install <nombre>@<marketplace>`.
Para verificar que el armado está bien, antes de compartirlo: `claude plugin validate` sobre el directorio del
marketplace, que chequea la sintaxis del JSON, los campos requeridos y cada entrada de plugin.

Sirve para probar todo el circuito —instalar, usar, desinstalar, actualizar— sin infraestructura y sin
comprometer a nadie.

> Los nombres exactos de los campos, y sobre todo cómo se declara el `source` de un plugin con ruta local,
> conviene confirmarlos contra la referencia oficial al momento de escribirlo: la documentación cambia.
> Un dato reportado pero sin confirmar: la versión del plugin en `marketplace.json` y en `plugin.json`
> tendrían que coincidir exactamente, o da error.

### Etapa 2: repo git interno (sigue sin depender de nadie)

El mismo marketplace, pero en un repo de Azure DevOps al que el equipo tenga acceso. Cada uno hace
`/plugin marketplace add <repo>` una vez y de ahí en más recibe las actualizaciones.

**Esto ya es un marketplace interno.** Lo que falta para el "oficial" de la empresa no es técnico: es decidir
dónde vive, quién lo mantiene, quién aprueba lo que entra y cómo se versiona. Mientras eso se define, el
equipo ya puede trabajar.

### Etapa 3: mover al marketplace oficial

Cuando esté definido, mover cuesta poco: los plugins no cambian, cambia el origen. Cada usuario quita el
marketplace viejo y agrega el nuevo. Si el repo se migra conservando la estructura, puede ser incluso solo un
cambio de URL.

Por eso la etapa 1 no es trabajo tirado: es el mismo contenido, publicado en otro lado.

## Dos cosas a resolver antes

### Quién trae el binario del MCP

El plugin necesita `dist/mcp.js`, que hoy se construye en este repo. Tres caminos:

| Camino | A favor | En contra |
|---|---|---|
| Apuntar al `mcp.js` de la extensión instalada | Cero duplicación | Frágil: depende de dónde instaló la extensión cada uno, y de que la tenga |
| El plugin trae su propio bundle | Autónomo, funciona sin la extensión | Hay que mantener las dos versiones en sincronía |
| Publicarlo como paquete npm interno | El más limpio; versionado explícito | Necesita un registro npm interno |

El tercero es el mejor destino; el segundo es el más razonable para empezar.

### Dos índices en memoria

Si corren la extensión y el MCP a la vez, hoy **cada uno indexa por su cuenta**: en Dragonfish son ~0,6 GB
cada uno. Está previsto como **P4.4, "una sola cache para la extensión y el MCP"** en [plan.md](plan.md).

Si el MCP se va a distribuir a todo el equipo por el marketplace, P4.4 deja de ser una mejora y pasa a ser un
requisito. Conviene subirlo de prioridad, o al menos no distribuir el MCP masivamente antes de resolverlo.

## Primer paso concreto propuesto

Un plugin mínimo, en una carpeta local, con dos cosas:

1. el servidor MCP declarado, apuntando al bundle;
2. el comando `/aplicar-paso`.

Valida el circuito completo con algo real y de riesgo bajo, y ya elimina dos fuentes de duplicación. Las
convenciones como skill vienen después, cuando el circuito esté probado.

## Referencias

- [Plugin marketplaces](https://code.claude.com/docs/en/plugin-marketplaces)
- [Marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference)
- [Plugin manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference)
