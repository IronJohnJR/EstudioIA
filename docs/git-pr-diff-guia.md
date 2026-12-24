# Guía: Ver cambios completos de un PR remoto (sin truncamiento)

Azure DevOps trunca archivos grandes en la vista web del PR. Estas son las formas de ver el diff completo desde la terminal.

---

## 1. Fetch + Diff (método principal)

```bash
# Traer ramas remotas actualizadas
git fetch origin

# Diff completo del PR (source vs target)
git diff origin/main...origin/feature-branch
```

## 2. Guardar diff en archivo

```bash
git diff origin/main...origin/feature-branch > pr-diff.patch
```

## 3. Overview: solo nombres de archivos cambiados

```bash
git diff --stat origin/main...origin/feature-branch
```

## 4. Azure DevOps CLI

```bash
# Instalar extensión (una sola vez)
az extension add --name azure-devops

# Diff del PR por ID
az repos pr diff --id <PR_ID> --org https://dev.azure.com/<org> --project <project>
```

## 5. Forzar diff completo (archivos grandes/binarios)

```bash
git diff --no-renames --full-index origin/main...origin/feature-branch
```

---

## Tips

| Sintaxis | Significado |
|----------|-------------|
| `...` (tres puntos) | Cambios de la rama feature desde que divergió (lo que muestra el PR) |
| `..` (dos puntos) | Diferencia directa entre dos commits (puede incluir cambios del target) |
| `-- path/to/file` | Filtrar un archivo específico |
| `--diff-filter=M` | Solo archivos modificados |
| `--diff-filter=A` | Solo archivos agregados |
| `--diff-filter=D` | Solo archivos eliminados |
