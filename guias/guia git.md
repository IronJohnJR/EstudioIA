**Git no lee un archivo de configuración versionado dentro del proyecto** por defecto (como `.gitconfig` en la raíz del repo), por seguridad. Lo que sí se puede hacer es **no tener `user.name` / `user.email` globales** para que Git te exija definirlos en cada repo (o usar inclusiones condicionales por carpeta), y en el caso de **credenciales** (`credential.helper`), en tu equipo ya tenés una configurada en `C:/Users/juanr/AppData/home/opt/Git/etc/gitconfig` (`manager`).

Entorno local git **sin autoría global** (para no cometer commits con identidad equivocada), **un default técnico para lo demás**, y **cada repo con su propia identidad** (o por carpeta).

### 1. Cómo dejar un default (sin que te tape la identidad de cada repo)

- Configurá solo lo general a nivel global (por ejemplo, rama inicial o editor), **sin** `user.name` ni `user.email`:

´´´Bash

git config --global init.defaultBranch main

´´´

*Verificación:* `git config --global --list` no debería mostrar `user.name` ni `user.email`. Se quita el usuario global con

´´´Bash

git config --global --unset user.name
git config --global --unset user.email


´´´

- Para que Git frene si olvidaste setear autor en un repo nuevo:

´´´Bash

git config --global user.useConfigOnly true

´´´

*Verificación:* al intentar hacer `git commit` en un repo sin `user.name`/`user.email` locales, Git aborta en lugar de adivinarlo desde el sistema.

*(Nota sobre credenciales: como `credential.helper` está en `C:/Users/juanr/AppData/home/opt/Git/etc/gitconfig`, si querés que un repo no reuse el caché global de HTTPS, es más directo usar SSH con un alias por cuenta en `~/.ssh/config` o poner el usuario en la URL remota, como `[https://IronJohnJR@github.com/](https://IronJohnJR@github.com/)...`.)*

### 2. Cómo configurar cada repositorio con la suya propia

Dentro de cada carpeta de repo:

´´´Bash

git config --local user.name "Tu Nombre"
git config --local user.email "tu-correo@ejemplo.com"

´´´

*Verificación:* `git config --local --list` muestra el `user.name` y `user.email` propios de ese repositorio.

### 3. Atajo si tenés carpetas separadas (por ejemplo, trabajo vs. personal)

En vez de repetir `--local` en 20 repos, podés incluir un archivo según la ruta en `~/.gitconfig`:

´´´Bash

\[includeIf "gitdir:C:/repos/trabajo/"\]
path = ~~/.gitconfig-trabajo~~
~~\[includeIf "gitdir:C:/repos/personal/"\]~~
~~path = ~~/.gitconfig-personal

´´´

*Verificación:* ejecutá `git config --show-scope --get user.email` dentro de un repo de cada carpeta y confirmá que toma el archivo correspondiente.

### 4. Si alguna vez necesitás "configuración del proyecto" en el repo

Podés mantener un archivo de referencia en el repo (por ejemplo `.git-user.example` o un script `setup-git.sh`) y aplicarlo al clonar:

´´´Bash

git config --local include.path ../.giconfig

´´´

(No es habitual dejarlo activo por defecto en equipos compartidos porque cada persona debe usar su propia cuenta, y Git exige rutas/permisos cuidados.)

Con el usuario local ya listo, ahora solo falta asegurarte de que la URL remota force la cuenta correcta en **Git Credential Manager**, borrar cualquier sesión vieja  que siga cacheada, y hacer el `push`.

1. **Incluí el usuario en la URL del remoto (`origin`)** Ejecutá dentro de la carpeta del repositorio:

´´´Bash

git remote set-url origin https://IronJohnJR@github.com/IronJohnJR/EstudioIA.git

´´´

**Borrá la credencial guardada de `rossanoj` en Windows** En la terminal:

´´´Bash

printf "protocol=https\\nhost=github.com\\n" | git credential-manager erase

´´´

*(Si preferís hacerlo de forma visual: **Panel de control -\> Administrador de credenciales -\> Credenciales de Windows**, buscá `git:[https://github.com](https://github.com)` y elegí **Quitar**.)* *Verificación:* Si volvés a ejecutar el comando, no debe devolver error ni quedar ninguna entrada de `github.com` asociada a `rossanoj` en el Administrador de credenciales.

- **Autenticate y hacé el `push`**

´´´Bash

git push -u origin main

´´´

*(Cambiá `main` por el nombre de tu rama si es otra.)*

- Cuando se abra la ventana de **Git Credential Manager** o el navegador, iniciá sesión con **`IronJohnJR`**.

- Si tu navegador predeterminado ya tiene abierta la sesión de `rossanoj`, primero cerrala o autorizá desde una ventana de incógnito. *Verificación:* El comando termina subiendo la rama `main` y vinculándola con `origin/main` sin mostrar el error `403`.

## Alternativa limpia si manejás más de una cuenta (SSH):

- Si querés evitar choques de tokens HTTPS entre cuentas, cambiá el remoto a una clave SSH asociada a la cuenta con acceso:

´´´Bash

git remote set-url origin git@github.com:IronJohnJR/EstudioIA.git
ssh -T [git@github.com](mailto:git@github.com)

´´´

### Excluir archivos versionados: `--skip-worktree`


´´´Bash

```
***git update-index --skip-worktree *.code-workpace**
```

´´´

### Volver a habilitar el seguimiento


´´´Bash

git update-index --no-skip-worktree config.json

´´´

### Opcion para excluir `multiarchivo`


´´´Bash

```
***git update-index --skip-worktree config.json .env *.code-workpace**
```

´´´

