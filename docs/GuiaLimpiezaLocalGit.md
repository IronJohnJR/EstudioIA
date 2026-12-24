# Guía de limpieza local de Git

Cómo liberar espacio y quitar referencias viejas después de usar ramas temporales (por ejemplo, merges de PRs con `master` para testear).

> **Nada de esto modifica el remoto (Azure DevOps).** Todos los comandos actúan solo sobre la carpeta `.git` local.

---

## 0. Diagnóstico (opcional)

```powershell
git count-objects -vH          # tamaño del repo; "garbage" = archivos temporales sin uso
git branch -vv                 # ramas locales y su upstream ([origin/...] o nada)
git remote prune origin --dry-run   # referencias origin/* que ya no existen en el remoto
git stash list                 # stashes pendientes
```

---

## 1. Borrar ramas locales temporales

```powershell
git branch -d NombreDeLaRama   # solo borra si ya está mergeada
git branch -D NombreDeLaRama   # fuerza el borrado (ramas de merge temporales)
```

- No se puede borrar la rama en la que estás parado: primero hacé `git switch master`.
- Borrar la rama solo elimina el puntero. Los commits quedan retenidos por el reflog hasta el paso 3.

---

## 2. Quitar referencias de ramas remotas que ya no existen

```powershell
git fetch --prune
```

Borra tus copias locales `origin/...` de ramas que ya se eliminaron en Azure, por ejemplo las de PRs ya cerrados. **No borra nada en el remoto.**

---

## 3. Liberar espacio en disco

Elegí **una** de las dos variantes.

### 3a. Conservadora (recomendada para uso habitual)

```powershell
git gc
```

- Compacta los packs y elimina los archivos temporales colgados (`tmp_pack_*`).
- Respeta los plazos por defecto: los commits de ramas borradas se mantienen recuperables durante unos 30 a 90 días.

### 3b. Agresiva (libera todo ya)

```powershell
git reflog expire --expire=now --all
git gc --prune=now
```

Los dos comandos van juntos y en este orden:

1. `git reflog expire --expire=now --all` vacía el historial de movimientos (reflog). Con eso, los commits de las ramas borradas quedan "inalcanzables", pero todavía no se borran del disco.
2. `git gc --prune=now` elimina inmediatamente esos objetos inalcanzables y compacta el resto.

Si corrés solo el segundo, el reflog sigue reteniendo los commits y casi no se libera nada. Si corrés solo el primero, no se borra nada del disco.

> ⚠️ **Después de 3b no hay vuelta atrás:** ya no se puede recuperar una rama borrada por error desde el reflog.
> El **stash se conserva** (`reflog expire --all` no lo toca). Si ya no lo necesitás: `git stash drop`.

---

## Recomendaciones

- Cerrá VS Code y cualquier otro proceso de git mientras corre `gc`, para evitar bloqueos de archivos en Windows.
- Borrá primero las ramas (paso 1): una rama que sigue existiendo retiene sus commits.
- Para verificar el resultado: `git count-objects -vH`. `garbage` debería quedar en 0 y `size-pack` debería bajar.

---

## Resumen rápido

```powershell
git switch master
git branch -D RamaTemporal1 RamaTemporal2
git fetch --prune
git gc                                   # conservador
# o, para liberar todo ya:
# git reflog expire --expire=now --all
# git gc --prune=now
git count-objects -vH                    # verificar
```
