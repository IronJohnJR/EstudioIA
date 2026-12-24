# Temas de Color para VS Code

## Cómo crear una extensión de tema

Una extensión de tema requiere solo dos archivos, sin TypeScript ni código compilado.

### Estructura de carpetas

```
mi-tema/
├── package.json
└── themes/
    └── mi-tema.json
```

### package.json base

```json
{
  "name": "mi-tema",
  "displayName": "Mi Tema",
  "version": "0.0.1",
  "engines": { "vscode": "^1.85.0" },
  "categories": ["Themes"],
  "contributes": {
    "themes": [
      {
        "label": "Mi Tema",
        "uiTheme": "vs-dark",
        "path": "./themes/mi-tema.json"
      }
    ]
  }
}
```

### Cómo probar sin publicar

**Opción 1 (más rápida):** Copiar la carpeta del tema a:
```
%USERPROFILE%\.vscode\extensions\
```
y reiniciar VS Code.

**Opción 2 (desarrollo):** Abrir la carpeta en VS Code y presionar `F5`. Se abrirá una ventana de extensión en modo debug.

### Tokens principales de la UI

| Token | Descripción |
|-------|-------------|
| `editor.background` | Fondo del editor principal |
| `sideBar.background` | Fondo de la barra lateral |
| `sideBar.border` | Borde de la barra lateral |
| `activityBar.background` | Fondo de la barra de actividad (iconos izquierda) |
| `titleBar.activeBackground` | Fondo de la barra de título |
| `menubar.selectionBackground` | Fondo de items seleccionados en la barra de menú |
| `menu.background` | Fondo del menú desplegable |
| `statusBar.background` | Fondo de la barra de estado (inferior) |
| `tab.activeBackground` | Fondo de la pestaña activa |

Referencia completa: https://code.visualstudio.com/api/references/theme-color

---

## Temas Generados

---

### Tema 1 — Electric Blue (`#281CFA`)

`themes/tema1.json`

```json
{
  "name": "Tema 1 - Electric Blue",
  "type": "dark",
  "colors": {
    "editor.background": "#0A0A1E",
    "editor.foreground": "#E8E8FF",
    "editorLineNumber.foreground": "#4A44BB",
    "editorCursor.foreground": "#7B70FF",

    "sideBar.background": "#281CFA",
    "sideBar.foreground": "#FFFFFF",
    "sideBar.border": "#4A40FF",
    "sideBarTitle.foreground": "#FFFFFF",
    "sideBarSectionHeader.background": "#1A0FB8",
    "sideBarSectionHeader.foreground": "#FFFFFF",

    "activityBar.background": "#1A0FB8",
    "activityBar.foreground": "#FFFFFF",
    "activityBar.border": "#0D0880",
    "activityBar.activeBorder": "#7B70FF",
    "activityBarBadge.background": "#7B70FF",
    "activityBarBadge.foreground": "#FFFFFF",

    "titleBar.activeBackground": "#1A0FB8",
    "titleBar.activeForeground": "#FFFFFF",
    "titleBar.inactiveBackground": "#0D0880",
    "titleBar.inactiveForeground": "#AAAACC",
    "titleBar.border": "#0D0880",

    "menubar.selectionBackground": "#281CFA",
    "menubar.selectionForeground": "#FFFFFF",
    "menu.background": "#1A0FB8",
    "menu.foreground": "#FFFFFF",
    "menu.selectionBackground": "#281CFA",
    "menu.selectionForeground": "#FFFFFF",
    "menu.border": "#4A40FF",

    "statusBar.background": "#281CFA",
    "statusBar.foreground": "#FFFFFF",
    "statusBar.border": "#4A40FF",
    "statusBar.noFolderBackground": "#1A0FB8",
    "statusBarItem.hoverBackground": "#4A40FF",

    "tab.activeBackground": "#1A1A3A",
    "tab.activeForeground": "#FFFFFF",
    "tab.inactiveBackground": "#0A0A1E",
    "tab.inactiveForeground": "#8880CC",
    "tab.border": "#281CFA",
    "tab.activeBorder": "#7B70FF",

    "editorGroup.border": "#281CFA",
    "panel.background": "#0A0A1E",
    "panel.border": "#281CFA",

    "input.background": "#12123A",
    "input.foreground": "#E8E8FF",
    "input.border": "#281CFA",
    "focusBorder": "#7B70FF",

    "button.background": "#281CFA",
    "button.foreground": "#FFFFFF",
    "button.hoverBackground": "#4A40FF",

    "list.activeSelectionBackground": "#281CFA",
    "list.activeSelectionForeground": "#FFFFFF",
    "list.hoverBackground": "#1A0FB840",
    "list.focusBackground": "#281CFA80"
  }
}
```

---

### Tema 2 — Deep Violet (`#5C00FF`)

`themes/tema2.json`

```json
{
  "name": "Tema 2 - Deep Violet",
  "type": "dark",
  "colors": {
    "editor.background": "#0D0020",
    "editor.foreground": "#EDE8FF",
    "editorLineNumber.foreground": "#5A3A99",
    "editorCursor.foreground": "#9B6AFF",

    "sideBar.background": "#5C00FF",
    "sideBar.foreground": "#FFFFFF",
    "sideBar.border": "#7A2AFF",
    "sideBarTitle.foreground": "#FFFFFF",
    "sideBarSectionHeader.background": "#4A00CC",
    "sideBarSectionHeader.foreground": "#FFFFFF",

    "activityBar.background": "#4A00CC",
    "activityBar.foreground": "#FFFFFF",
    "activityBar.border": "#380099",
    "activityBar.activeBorder": "#9B6AFF",
    "activityBarBadge.background": "#9B6AFF",
    "activityBarBadge.foreground": "#FFFFFF",

    "titleBar.activeBackground": "#4A00CC",
    "titleBar.activeForeground": "#FFFFFF",
    "titleBar.inactiveBackground": "#380099",
    "titleBar.inactiveForeground": "#BBAAEE",
    "titleBar.border": "#380099",

    "menubar.selectionBackground": "#5C00FF",
    "menubar.selectionForeground": "#FFFFFF",
    "menu.background": "#4A00CC",
    "menu.foreground": "#FFFFFF",
    "menu.selectionBackground": "#5C00FF",
    "menu.selectionForeground": "#FFFFFF",
    "menu.border": "#7A2AFF",

    "statusBar.background": "#5C00FF",
    "statusBar.foreground": "#FFFFFF",
    "statusBar.border": "#7A2AFF",
    "statusBar.noFolderBackground": "#4A00CC",
    "statusBarItem.hoverBackground": "#7A2AFF",

    "tab.activeBackground": "#1A003A",
    "tab.activeForeground": "#FFFFFF",
    "tab.inactiveBackground": "#0D0020",
    "tab.inactiveForeground": "#8855CC",
    "tab.border": "#5C00FF",
    "tab.activeBorder": "#9B6AFF",

    "editorGroup.border": "#5C00FF",
    "panel.background": "#0D0020",
    "panel.border": "#5C00FF",

    "input.background": "#1A0040",
    "input.foreground": "#EDE8FF",
    "input.border": "#5C00FF",
    "focusBorder": "#9B6AFF",

    "button.background": "#5C00FF",
    "button.foreground": "#FFFFFF",
    "button.hoverBackground": "#7A2AFF",

    "list.activeSelectionBackground": "#5C00FF",
    "list.activeSelectionForeground": "#FFFFFF",
    "list.hoverBackground": "#4A00CC40",
    "list.focusBackground": "#5C00FF80"
  }
}
```

---

### Tema 3 — Forest Green (`#285A48`)

`themes/tema3.json`

```json
{
  "name": "Tema 3 - Forest Green",
  "type": "dark",
  "colors": {
    "editor.background": "#0A1810",
    "editor.foreground": "#D4EDE0",
    "editorLineNumber.foreground": "#3A7A5A",
    "editorCursor.foreground": "#5DBB8A",

    "sideBar.background": "#285A48",
    "sideBar.foreground": "#FFFFFF",
    "sideBar.border": "#3A7A5A",
    "sideBarTitle.foreground": "#FFFFFF",
    "sideBarSectionHeader.background": "#1B3D31",
    "sideBarSectionHeader.foreground": "#FFFFFF",

    "activityBar.background": "#1B3D31",
    "activityBar.foreground": "#FFFFFF",
    "activityBar.border": "#122A21",
    "activityBar.activeBorder": "#5DBB8A",
    "activityBarBadge.background": "#5DBB8A",
    "activityBarBadge.foreground": "#000000",

    "titleBar.activeBackground": "#1B3D31",
    "titleBar.activeForeground": "#FFFFFF",
    "titleBar.inactiveBackground": "#122A21",
    "titleBar.inactiveForeground": "#A0C8B0",
    "titleBar.border": "#122A21",

    "menubar.selectionBackground": "#285A48",
    "menubar.selectionForeground": "#FFFFFF",
    "menu.background": "#1B3D31",
    "menu.foreground": "#FFFFFF",
    "menu.selectionBackground": "#285A48",
    "menu.selectionForeground": "#FFFFFF",
    "menu.border": "#3A7A5A",

    "statusBar.background": "#285A48",
    "statusBar.foreground": "#FFFFFF",
    "statusBar.border": "#3A7A5A",
    "statusBar.noFolderBackground": "#1B3D31",
    "statusBarItem.hoverBackground": "#3A7A5A",

    "tab.activeBackground": "#0E2018",
    "tab.activeForeground": "#FFFFFF",
    "tab.inactiveBackground": "#0A1810",
    "tab.inactiveForeground": "#6A9980",
    "tab.border": "#285A48",
    "tab.activeBorder": "#5DBB8A",

    "editorGroup.border": "#285A48",
    "panel.background": "#0A1810",
    "panel.border": "#285A48",

    "input.background": "#122A21",
    "input.foreground": "#D4EDE0",
    "input.border": "#285A48",
    "focusBorder": "#5DBB8A",

    "button.background": "#285A48",
    "button.foreground": "#FFFFFF",
    "button.hoverBackground": "#3A7A5A",

    "list.activeSelectionBackground": "#285A48",
    "list.activeSelectionForeground": "#FFFFFF",
    "list.hoverBackground": "#1B3D3140",
    "list.focusBackground": "#285A4880"
  }
}
```

---

### Tema 4 — Navy Blue (`#000080`)

`themes/tema4.json`

```json
{
  "name": "Tema 4 - Navy Blue",
  "type": "dark",
  "colors": {
    "editor.background": "#00001A",
    "editor.foreground": "#D8DDFF",
    "editorLineNumber.foreground": "#2A2A80",
    "editorCursor.foreground": "#5555FF",

    "sideBar.background": "#000080",
    "sideBar.foreground": "#FFFFFF",
    "sideBar.border": "#2A2AAA",
    "sideBarTitle.foreground": "#FFFFFF",
    "sideBarSectionHeader.background": "#000060",
    "sideBarSectionHeader.foreground": "#FFFFFF",

    "activityBar.background": "#000060",
    "activityBar.foreground": "#FFFFFF",
    "activityBar.border": "#000040",
    "activityBar.activeBorder": "#6666FF",
    "activityBarBadge.background": "#5555FF",
    "activityBarBadge.foreground": "#FFFFFF",

    "titleBar.activeBackground": "#000060",
    "titleBar.activeForeground": "#FFFFFF",
    "titleBar.inactiveBackground": "#000040",
    "titleBar.inactiveForeground": "#8888CC",
    "titleBar.border": "#000040",

    "menubar.selectionBackground": "#000080",
    "menubar.selectionForeground": "#FFFFFF",
    "menu.background": "#000060",
    "menu.foreground": "#FFFFFF",
    "menu.selectionBackground": "#000080",
    "menu.selectionForeground": "#FFFFFF",
    "menu.border": "#2A2AAA",

    "statusBar.background": "#000080",
    "statusBar.foreground": "#FFFFFF",
    "statusBar.border": "#2A2AAA",
    "statusBar.noFolderBackground": "#000060",
    "statusBarItem.hoverBackground": "#2A2AAA",

    "tab.activeBackground": "#00002A",
    "tab.activeForeground": "#FFFFFF",
    "tab.inactiveBackground": "#00001A",
    "tab.inactiveForeground": "#5555AA",
    "tab.border": "#000080",
    "tab.activeBorder": "#6666FF",

    "editorGroup.border": "#000080",
    "panel.background": "#00001A",
    "panel.border": "#000080",

    "input.background": "#000040",
    "input.foreground": "#D8DDFF",
    "input.border": "#000080",
    "focusBorder": "#5555FF",

    "button.background": "#000080",
    "button.foreground": "#FFFFFF",
    "button.hoverBackground": "#2A2AAA",

    "list.activeSelectionBackground": "#000080",
    "list.activeSelectionForeground": "#FFFFFF",
    "list.hoverBackground": "#00006040",
    "list.focusBackground": "#00008080"
  }
}
```

---

### Tema 5 — Dark Plum (`#500073`)

`themes/tema5.json`

```json
{
  "name": "Tema 5 - Dark Plum",
  "type": "dark",
  "colors": {
    "editor.background": "#180026",
    "editor.foreground": "#EDD8FF",
    "editorLineNumber.foreground": "#6A2A8A",
    "editorCursor.foreground": "#BB55EE",

    "sideBar.background": "#500073",
    "sideBar.foreground": "#FFFFFF",
    "sideBar.border": "#7A2AAA",
    "sideBarTitle.foreground": "#FFFFFF",
    "sideBarSectionHeader.background": "#3A0054",
    "sideBarSectionHeader.foreground": "#FFFFFF",

    "activityBar.background": "#3A0054",
    "activityBar.foreground": "#FFFFFF",
    "activityBar.border": "#280038",
    "activityBar.activeBorder": "#BB55EE",
    "activityBarBadge.background": "#BB55EE",
    "activityBarBadge.foreground": "#FFFFFF",

    "titleBar.activeBackground": "#3A0054",
    "titleBar.activeForeground": "#FFFFFF",
    "titleBar.inactiveBackground": "#280038",
    "titleBar.inactiveForeground": "#CC88EE",
    "titleBar.border": "#280038",

    "menubar.selectionBackground": "#500073",
    "menubar.selectionForeground": "#FFFFFF",
    "menu.background": "#3A0054",
    "menu.foreground": "#FFFFFF",
    "menu.selectionBackground": "#500073",
    "menu.selectionForeground": "#FFFFFF",
    "menu.border": "#7A2AAA",

    "statusBar.background": "#500073",
    "statusBar.foreground": "#FFFFFF",
    "statusBar.border": "#7A2AAA",
    "statusBar.noFolderBackground": "#3A0054",
    "statusBarItem.hoverBackground": "#7A2AAA",

    "tab.activeBackground": "#280038",
    "tab.activeForeground": "#FFFFFF",
    "tab.inactiveBackground": "#180026",
    "tab.inactiveForeground": "#8844AA",
    "tab.border": "#500073",
    "tab.activeBorder": "#BB55EE",

    "editorGroup.border": "#500073",
    "panel.background": "#180026",
    "panel.border": "#500073",

    "input.background": "#280038",
    "input.foreground": "#EDD8FF",
    "input.border": "#500073",
    "focusBorder": "#BB55EE",

    "button.background": "#500073",
    "button.foreground": "#FFFFFF",
    "button.hoverBackground": "#7A2AAA",

    "list.activeSelectionBackground": "#500073",
    "list.activeSelectionForeground": "#FFFFFF",
    "list.hoverBackground": "#3A005440",
    "list.focusBackground": "#50007380"
  }
}
```

---

### Tema 6 — Dark Teal (`#1B4242`)

`themes/tema6.json`

```json
{
  "name": "Tema 6 - Dark Teal",
  "type": "dark",
  "colors": {
    "editor.background": "#081818",
    "editor.foreground": "#D4EDED",
    "editorLineNumber.foreground": "#2A6262",
    "editorCursor.foreground": "#44BBBB",

    "sideBar.background": "#1B4242",
    "sideBar.foreground": "#FFFFFF",
    "sideBar.border": "#2A6262",
    "sideBarTitle.foreground": "#FFFFFF",
    "sideBarSectionHeader.background": "#122E2E",
    "sideBarSectionHeader.foreground": "#FFFFFF",

    "activityBar.background": "#122E2E",
    "activityBar.foreground": "#FFFFFF",
    "activityBar.border": "#0A1E1E",
    "activityBar.activeBorder": "#44BBBB",
    "activityBarBadge.background": "#44BBBB",
    "activityBarBadge.foreground": "#000000",

    "titleBar.activeBackground": "#122E2E",
    "titleBar.activeForeground": "#FFFFFF",
    "titleBar.inactiveBackground": "#0A1E1E",
    "titleBar.inactiveForeground": "#88BBBB",
    "titleBar.border": "#0A1E1E",

    "menubar.selectionBackground": "#1B4242",
    "menubar.selectionForeground": "#FFFFFF",
    "menu.background": "#122E2E",
    "menu.foreground": "#FFFFFF",
    "menu.selectionBackground": "#1B4242",
    "menu.selectionForeground": "#FFFFFF",
    "menu.border": "#2A6262",

    "statusBar.background": "#1B4242",
    "statusBar.foreground": "#FFFFFF",
    "statusBar.border": "#2A6262",
    "statusBar.noFolderBackground": "#122E2E",
    "statusBarItem.hoverBackground": "#2A6262",

    "tab.activeBackground": "#0E2828",
    "tab.activeForeground": "#FFFFFF",
    "tab.inactiveBackground": "#081818",
    "tab.inactiveForeground": "#448888",
    "tab.border": "#1B4242",
    "tab.activeBorder": "#44BBBB",

    "editorGroup.border": "#1B4242",
    "panel.background": "#081818",
    "panel.border": "#1B4242",

    "input.background": "#0A1E1E",
    "input.foreground": "#D4EDED",
    "input.border": "#1B4242",
    "focusBorder": "#44BBBB",

    "button.background": "#1B4242",
    "button.foreground": "#FFFFFF",
    "button.hoverBackground": "#2A6262",

    "list.activeSelectionBackground": "#1B4242",
    "list.activeSelectionForeground": "#FFFFFF",
    "list.hoverBackground": "#122E2E40",
    "list.focusBackground": "#1B424280"
  }
}
```

---

### Tema 7 — Dark Crimson (`#872341`)

`themes/tema7.json`

```json
{
  "name": "Tema 7 - Dark Crimson",
  "type": "dark",
  "colors": {
    "editor.background": "#1A0008",
    "editor.foreground": "#FFD8E0",
    "editorLineNumber.foreground": "#8A3A52",
    "editorCursor.foreground": "#FF6688",

    "sideBar.background": "#872341",
    "sideBar.foreground": "#FFFFFF",
    "sideBar.border": "#AA3A5A",
    "sideBarTitle.foreground": "#FFFFFF",
    "sideBarSectionHeader.background": "#5E1830",
    "sideBarSectionHeader.foreground": "#FFFFFF",

    "activityBar.background": "#5E1830",
    "activityBar.foreground": "#FFFFFF",
    "activityBar.border": "#40101F",
    "activityBar.activeBorder": "#FF6688",
    "activityBarBadge.background": "#FF6688",
    "activityBarBadge.foreground": "#FFFFFF",

    "titleBar.activeBackground": "#5E1830",
    "titleBar.activeForeground": "#FFFFFF",
    "titleBar.inactiveBackground": "#40101F",
    "titleBar.inactiveForeground": "#DDAAAA",
    "titleBar.border": "#40101F",

    "menubar.selectionBackground": "#872341",
    "menubar.selectionForeground": "#FFFFFF",
    "menu.background": "#5E1830",
    "menu.foreground": "#FFFFFF",
    "menu.selectionBackground": "#872341",
    "menu.selectionForeground": "#FFFFFF",
    "menu.border": "#AA3A5A",

    "statusBar.background": "#872341",
    "statusBar.foreground": "#FFFFFF",
    "statusBar.border": "#AA3A5A",
    "statusBar.noFolderBackground": "#5E1830",
    "statusBarItem.hoverBackground": "#AA3A5A",

    "tab.activeBackground": "#2A0A14",
    "tab.activeForeground": "#FFFFFF",
    "tab.inactiveBackground": "#1A0008",
    "tab.inactiveForeground": "#AA5566",
    "tab.border": "#872341",
    "tab.activeBorder": "#FF6688",

    "editorGroup.border": "#872341",
    "panel.background": "#1A0008",
    "panel.border": "#872341",

    "input.background": "#40101F",
    "input.foreground": "#FFD8E0",
    "input.border": "#872341",
    "focusBorder": "#FF6688",

    "button.background": "#872341",
    "button.foreground": "#FFFFFF",
    "button.hoverBackground": "#AA3A5A",

    "list.activeSelectionBackground": "#872341",
    "list.activeSelectionForeground": "#FFFFFF",
    "list.hoverBackground": "#5E183040",
    "list.focusBackground": "#87234180"
  }
}
```

---

## Instalación rápida (sin publicar)

Para cada tema, crear la carpeta en:
```
%USERPROFILE%\.vscode\extensions\tema1\
                                  tema2\
                                  ...
```

Con la estructura:
```
tema1/
├── package.json   ← cambiar "name", "displayName" y "label" por "Tema 1 - Electric Blue"
└── themes/
    └── tema1.json ← pegar el JSON del tema correspondiente
```

Luego: `Ctrl+Shift+P` → **Color Theme** → seleccionar el tema instalado.
