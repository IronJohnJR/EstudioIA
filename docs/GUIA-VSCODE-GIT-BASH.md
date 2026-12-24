# Accesos de VS Code desde Git Bash

Esta guía resume cómo abrir las soluciones Organic en Visual Studio Code usando nombres cortos desde Git Bash.

## Archivo de configuración

La configuración quedó aplicada en el perfil de Git Bash del usuario:

`C:\Users\jrossano\.bashrc`

Si se modifica ese archivo, para recargar los cambios en la sesión actual de Git Bash se puede ejecutar:

```bash
source ~/.bashrc
```

## Formas de uso

### Opción 1: usando `code`

```bash
code Core
code Drawing
code Generator
code Feline
code Dragonfish
code ZL
```

### Opción 2: usando `vscode`

```bash
vscode Core
vscode Drawing
vscode Generator
vscode Feline
vscode Dragonfish
vscode ZL
```

### Opción 3: usando aliases directos

```bash
code-core
code-drawing
code-generator
code-feline
code-dragonfish
code-zl
```

También existen las variantes con prefijo `vscode-`:

```bash
vscode-core
vscode-drawing
vscode-generator
vscode-feline
vscode-dragonfish
vscode-zl
```

## Qué hace internamente

Cada nombre corto abre el archivo `settings.<solucion>.code-workspace` correspondiente.

Ejemplos:

```bash
code Dragonfish
```

equivale a:

```bash
code C:/LinceV3/settings.dragonfish.code-workspace
```

```bash
code Feline
```

equivale a:

```bash
code C:/LinceV3/settings.feline.code-workspace
```

En el caso de ZL:

```bash
code ZL
```

equivale a:

```bash
code C:/LinceV3/Organic.ZL/settings.zl.code-workspace
```

## Compatibilidad

El wrapper respeta el uso normal de VS Code. Si el primer argumento no coincide con una solución conocida, `code` sigue funcionando como siempre.

Ejemplos válidos que no cambian de comportamiento:

```bash
code .
code --help
code /c/LinceV3/Organic.Feline
```