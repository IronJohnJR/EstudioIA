# Inyección de Dependencias y desacoplo del framework de test en Visual FoxPro

## Contexto

Dos problemas relacionados a resolver antes de empezar:

1. Cómo implementar inyección de dependencias en Visual FoxPro.
2. Cómo lograr que cada proyecto (AplicacionNucleo, AplicacionFelino, AplicacionColorYTalle) instancie sus propios servicios y componentes en su `_Screen.Zoo.App`, sin acoplar el conocimiento del framework de test (Zoo) al código de negocio.

La solución al segundo problema depende de la del primero.

---

## 1. Inyección de dependencias en Visual FoxPro

VFP no trae un contenedor de DI nativo, pero el patrón se puede lograr con las piezas que sí tiene: `NEWOBJECT()`, PEMs dinámicos y clases base "abstractas" (por convención, ya que VFP no tiene interfaces reales — se resuelve con duck typing).

### a) Inyección por constructor/Init

```foxpro
DEFINE CLASS ServicioFacturacion AS Custom
    oRepositorio = .NULL.
    oLogger = .NULL.

    FUNCTION Init(toRepositorio, toLogger)
        THIS.oRepositorio = toRepositorio
        THIS.oLogger = toLogger
    ENDFUNC
ENDDEFINE
```

Quien arma el objeto le pasa las dependencias ya resueltas. Es simple, pero alguien tiene que "armar" ese árbol de objetos — ahí entra el contenedor.

### b) Un contenedor mínimo (Service Locator / Registry)

```foxpro
DEFINE CLASS Contenedor AS Custom
    HIDDEN oServicios

    FUNCTION Init()
        THIS.oServicios = CREATEOBJECT("Collection")
    ENDFUNC

    FUNCTION Registrar(tcClave, toInstancia)
        IF THIS.oServicios.GetKey(tcClave) > 0
            THIS.oServicios.Remove(tcClave)
        ENDIF
        THIS.oServicios.Add(toInstancia, tcClave)
    ENDFUNC

    FUNCTION Resolver(tcClave)
        RETURN THIS.oServicios.Item(tcClave)
    ENDFUNC
ENDDEFINE
```

### c) Resolución dinámica de clases (para no acoplar tipos concretos)

```foxpro
FUNCTION CrearServicio(tcNombreClase, tcLibreria)
    RETURN NEWOBJECT(tcNombreClase, tcLibreria)
ENDFUNC
```

Esto permite decidir en tiempo de ejecución (o desde un `.ini`) qué implementación concreta se instancia, sin que el código que consume el servicio sepa el nombre de la clase concreta. Solo conoce el "contrato" (los métodos que espera que existan).

Con esto están los tres ingredientes clásicos de DI: **contenedor**, **registro de servicios** y **resolución por contrato**, aunque en VFP el "contrato" sea informal.

---

## 2. Desacoplar la instanciación de cada app del framework de test (Zoo)

El problema real no es "cómo inyecto", sino **quién decide qué se registra en `_Screen.Zoo.App`**. Si ese "quién" vive dentro de las clases de negocio (AplicacionNucleo, AplicacionFelino, AplicacionColorYTalle), se les está metiendo conocimiento de Zoo donde no corresponde.

### Solución: patrón Composition Root

Un único punto, por proyecto, que es el *único* lugar que conoce tanto las clases de negocio como el framework Zoo. Todo lo demás es ciego a Zoo.

### Estructura sugerida

```
AplicacionNucleo/
  Servicios/           <- clases de negocio, NO conocen Zoo
  AppNucleo.prg        <- implementa contrato "IApp" (Init, Run, etc.)
  BootstrapNucleo.prg  <- ÚNICO archivo que toca _Screen.Zoo.App
```

(Análogo para AplicacionFelino y AplicacionColorYTalle.)

### Contrato común (informal, por convención)

```foxpro
DEFINE CLASS AppBase AS Custom
    FUNCTION Iniciar()
        ERROR "Debe implementarse en la subclase"
    ENDFUNC

    FUNCTION Resolver(tcServicio)
        ERROR "Debe implementarse en la subclase"
    ENDFUNC
ENDDEFINE
```

### Cada app implementa su propio bootstrap de servicios, sin saber nada de Zoo

```foxpro
DEFINE CLASS AppNucleo AS AppBase
    HIDDEN oContenedor

    FUNCTION Iniciar()
        THIS.oContenedor = CREATEOBJECT("Contenedor")
        THIS.oContenedor.Registrar("Repositorio", CREATEOBJECT("RepositorioNucleo"))
        THIS.oContenedor.Registrar("Logger", CREATEOBJECT("LoggerArchivo"))
        THIS.oContenedor.Registrar("ServicioPrincipal", ;
            CREATEOBJECT("ServicioNucleo", THIS.oContenedor.Resolver("Repositorio")))
    ENDFUNC

    FUNCTION Resolver(tcServicio)
        RETURN THIS.oContenedor.Resolver(tcServicio)
    ENDFUNC
ENDDEFINE
```

### El único punto que conoce Zoo

```foxpro
* BootstrapNucleo.prg
LOCAL oApp
oApp = CREATEOBJECT("AppNucleo")
oApp.Iniciar()
_Screen.AddProperty("Zoo")
_Screen.Zoo.AddProperty("App", oApp)
```

Cada proyecto (Felino, ColorYTalle) tiene su propio `Bootstrap*.prg` análogo, con su propia `App*` que hereda de `AppBase`. El framework Zoo, al correr los tests, solo necesita saber que `_Screen.Zoo.App` responde a `Resolver()` — no le importa si es Nucleo, Felino o ColorYTalle.

### Por qué esto resuelve el problema

- Las clases de negocio (`ServicioNucleo`, `RepositorioNucleo`, etc.) nunca importan ni referencian Zoo. Se pueden testear o reusar fuera del framework de test sin arrastrar esa dependencia.
- La variabilidad entre proyectos (qué servicios instancia cada uno) vive en el bootstrap de cada proyecto, no en un `IF cAplicacion = "Nucleo"` disperso en código compartido.
- Si mañana cambia el framework de test (o la app corre fuera de Zoo, en producción), solo se reemplaza el bootstrap — el resto del árbol de objetos no se entera.

---

## Próximos pasos posibles

- Definir cómo manejar dependencias compartidas entre los tres proyectos (si hay servicios comunes a Nucleo/Felino/ColorYTalle).
- Estructurar el método `Resolver()` para que Zoo pueda pedir servicios por nombre de forma genérica en sus asserts.
