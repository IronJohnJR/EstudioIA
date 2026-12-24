# Guía: cerrar un merge en Git (y limpiar un merge que quedó "colgado")

## El síntoma

Después de mergear (por ejemplo, `master` en tu rama), `git status` muestra:

```
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)
```

Puede pasar aunque el commit de merge **ya exista** en el historial (`git log` lo muestra).

## Por qué pasa

Pasa cuando se mezclan dos formas de cerrar el merge. Lo habitual es que el commit se haga
desde VS Code mientras la terminal tiene abierto el editor del mensaje de `git commit`, o que
ese editor se cierre mal. El commit se crea, pero Git no borra los archivos de estado
`.git/MERGE_HEAD` y `.git/MERGE_MSG`.

## 1. Diagnosticar: ¿el merge está pendiente o ya se hizo?

```
git status
git log --oneline --graph -5
git rev-parse HEAD^2
type .git\MERGE_HEAD          # PowerShell/cmd  (en Git Bash: cat .git/MERGE_HEAD)
git diff --cached --stat HEAD
git diff --stat
```

- **Si `HEAD` es un commit de merge, `HEAD^2` coincide con el contenido de `MERGE_HEAD` y los dos `git diff` salen vacíos**,
  el merge ya está hecho y solo quedaron restos. Seguí el **paso 2**.
- **Si `HEAD` no es el merge**, o hay cambios en stage, el merge está realmente pendiente. Seguí el **paso 3**.

## 2. Limpiar un merge que ya está commiteado

```
git merge --quit
git status    # debe decir: nothing to commit, working tree clean
```

`git merge --quit` solo borra el estado de merge. **No toca commits ni archivos.**

> ⚠️ En este caso **no** uses `git merge --abort`: intenta devolver los archivos al estado
> anterior al merge.

## 3. Cerrar un merge pendiente

Elegí **una sola** de estas formas. No cierres el merge desde VS Code y desde la terminal a la vez.

### Desde VS Code
1. Abrí el panel **Source Control**.
2. Revisá el mensaje, que viene precargado con `Merge branch '...' into ...`.
3. Tocá **Commit**.
4. Si había una terminal esperando con `git commit`, cerrala o salí del editor sin guardar.

### Desde la terminal, sin abrir editor

```
git commit --no-edit
```

Usa el mensaje que Git ya preparó en `.git/MERGE_MSG` y cierra el merge.

### Si se abrió un editor en la terminal

| Editor | Aceptar y cerrar             | Abortar                        |
|--------|------------------------------|--------------------------------|
| Vim    | `Esc`, `:wq`, `Enter`        | `Esc`, `:cq`, `Enter`          |
| Nano   | `Ctrl+O`, `Enter`, `Ctrl+X`  | `Ctrl+X` y responder `N`       |

## 4. Recomendado: usar VS Code como editor de Git

```
git config --global core.editor "code --wait"
```

Con esto, cuando Git pida un mensaje se abre una pestaña en VS Code. **Guardar y cerrar la pestaña** acepta el mensaje.

## 5. ¿Y si quiero eliminar el commit de merge?

Eso es distinto de limpiar el estado. Requiere `git reset` y, si la rama ya se subió a
`origin`, reescribir el remoto con un force push (`git push --force-with-lease`).
Antes de hacerlo, coordinalo con quien comparta la rama.

## Resumen rápido

| Situación                                               | Comando              |
|---------------------------------------------------------|----------------------|
| Merge pendiente, cerrarlo con el mensaje por defecto    | `git commit --no-edit` |
| Merge ya commiteado pero sigue "still merging"          | `git merge --quit`   |
| Cancelar un merge en curso y volver a como estaba antes | `git merge --abort`  |
