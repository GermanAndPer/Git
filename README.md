
# 🧠 Referencia Completa de Comandos GIT
> Mis Lista de Comandos de GIT y mis comentarios para usos particulares.
> Organizada por categorías e importancia de uso

---

## 📊 Escala de Importancia

| Nivel | Descripción |
|-------|-------------|
| 🔴 **Crítico** | Uso diario, esencial para cualquier flujo de trabajo |
| 🟠 **Alto** | Frecuente en proyectos reales y equipos |
| 🟡 **Medio** | Situaciones específicas o avanzadas |
| 🟢 **Avanzado** | Power users, automatización y casos edge |

---

## 1. ⚙️ Configuración Inicial

| Importancia | Comando | Descripción |
|-------------|---------|-------------|
| 🔴 | `git config --global user.name "Tu Nombre"` | Establece el nombre de usuario global |
| 🔴 | `git config --global user.email "tu@email.com"` | Establece el email global |
| 🟠 | `git config --global core.editor "code --wait"` | Define el editor por defecto (VSCode) |
| 🟠 | `git config --global init.defaultBranch main` | Cambia rama por defecto a `main` |
| 🟡 | `git config --list` | Lista toda la configuración activa |
| 🟡 | `git config --global alias.st status` | Crea un alias de comando |
| 🟢 | `git config --global core.autocrlf input` | Manejo de saltos de línea (Linux/Mac) |

---

## 2. 🚀 Inicialización y Clonación

| Importancia | Comando | Descripción |
|-------------|---------|-------------|
| 🔴 | `git init` | Inicializa un repositorio Git en el directorio actual |
| 🔴 | `git clone <url>` | Clona un repositorio remoto |
| 🟠 | `git clone <url> <directorio>` | Clona en un directorio con nombre específico |
| 🟡 | `git clone --depth 1 <url>` | Clona solo el último commit (shallow clone) |
| 🟡 | `git clone --branch <rama> <url>` | Clona una rama específica |

---

## 3. 📁 Estado y Seguimiento de Archivos

| Importancia | Comando | Descripción |
|-------------|---------|-------------|
| 🔴 | `git status` | Muestra el estado del repositorio |
| 🔴 | `git add <archivo>` | Agrega un archivo al staging area |
| 🔴 | `git add .` | Agrega todos los cambios al staging area |
| 🔴 | `git add -p` | Agrega cambios de forma interactiva (por hunks) |
| 🟠 | `git rm <archivo>` | Elimina un archivo del repositorio y del disco |
| 🟠 | `git rm --cached <archivo>` | Deja de rastrear un archivo sin eliminarlo del disco |
| 🟡 | `git mv <origen> <destino>` | Mueve o renombra un archivo rastreado |

---

## 4. 💾 Commits

| Importancia | Comando | Descripción |
|-------------|---------|-------------|
| 🔴 | `git commit -m "mensaje"` | Crea un commit con mensaje |
| 🔴 | `git commit -am "mensaje"` | Add + commit de archivos rastreados en un paso |
| 🟠 | `git commit --amend -m "nuevo mensaje"` | Modifica el último commit (mensaje o contenido) |
| 🟠 | `git commit --amend --no-edit` | Añade cambios al último commit sin cambiar el mensaje |
| 🟡 | `git commit --allow-empty -m "mensaje"` | Crea un commit vacío (útil para CI/CD) |

---

## 5. 🌿 Ramas (Branches)

| Importancia | Comando | Descripción |
|-------------|---------|-------------|
| 🔴 | `git branch` | Lista las ramas locales |
| 🔴 | `git branch <nombre>` | Crea una nueva rama |
| 🔴 | `git switch <rama>` | Cambia a una rama existente |
| 🔴 | `git switch -c <nueva-rama>` | Crea y cambia a una nueva rama |
| 🟠 | `git branch -d <rama>` | Elimina una rama (seguro, solo si está mergeada) |
| 🟠 | `git branch -D <rama>` | Elimina una rama forzosamente |
| 🟠 | `git branch -m <nuevo-nombre>` | Renombra la rama actual |
| 🟠 | `git branch -a` | Lista todas las ramas (locales y remotas) |
| 🟡 | `git branch --merged` | Muestra ramas ya mergeadas en la actual |
| 🟡 | `git branch --no-merged` | Muestra ramas sin mergear |

> ⚠️ `git checkout` sigue funcionando pero `git switch` y `git restore` son los comandos modernos recomendados desde Git 2.23.

---

## 6. 🔀 Fusión e Integración (Merge / Rebase)

| Importancia | Comando | Descripción |
|-------------|---------|-------------|
| 🔴 | `git merge <rama>` | Fusiona la rama indicada en la actual |
| 🟠 | `git merge --no-ff <rama>` | Merge sin fast-forward (preserva historial) |
| 🟠 | `git merge --squash <rama>` | Combina todos los commits en uno antes de mergear |
| 🟠 | `git merge --abort` | Cancela un merge en conflicto |
| 🟠 | `git rebase <rama>` | Reaplica commits sobre otra base |
| 🟡 | `git rebase -i HEAD~<N>` | Rebase interactivo de los últimos N commits |
| 🟡 | `git rebase --abort` | Cancela un rebase en progreso |
| 🟡 | `git rebase --continue` | Continúa el rebase tras resolver conflictos |
| 🟢 | `git rerere` | Reutiliza resoluciones de conflictos previas |

---

## 7. 🌐 Repositorios Remotos

| Importancia | Comando | Descripción |
|-------------|---------|-------------|
| 🔴 | `git remote -v` | Lista los remotos configurados |
| 🔴 | `git fetch` | Descarga cambios remotos sin fusionar |
| 🔴 | `git pull` | Fetch + merge de la rama actual |
| 🔴 | `git push origin <rama>` | Sube commits al remoto |
| 🟠 | `git remote add origin <url>` | Vincula un remoto llamado `origin` |
| 🟠 | `git push -u origin <rama>` | Sube y establece tracking de rama |
| 🟠 | `git push --force-with-lease` | Push forzado seguro (valida que nadie más haya subido) |
| 🟠 | `git pull --rebase` | Pull usando rebase en lugar de merge |
| 🟡 | `git remote rename <viejo> <nuevo>` | Renombra un remoto |
| 🟡 | `git remote remove <nombre>` | Elimina un remoto |
| 🟡 | `git push origin --delete <rama>` | Elimina una rama remota |
| 🟢 | `git push --force` | ⚠️ Push forzado (peligroso en ramas compartidas) |

---

## 8. 🔍 Historial y Logs

| Importancia | Comando | Descripción |
|-------------|---------|-------------|
| 🔴 | `git log` | Muestra el historial de commits |
| 🔴 | `git log --oneline` | Historial resumido en una línea por commit |
| 🟠 | `git log --oneline --graph --all` | Historial visual de todas las ramas |
| 🟠 | `git log -p` | Muestra los cambios de cada commit (diff) |
| 🟠 | `git log --author="Nombre"` | Filtra commits por autor |
| 🟠 | `git log --since="2 weeks ago"` | Filtra commits por fecha |
| 🟡 | `git log --grep="texto"` | Busca commits por mensaje |
| 🟡 | `git log -S "código"` | Busca commits que añaden/eliminan una cadena |
| 🟡 | `git shortlog -sn` | Resumen de commits por autor |
| 🟢 | `git log --follow <archivo>` | Historial de un archivo incluyendo renombres |

---

## 9. 🔎 Inspección y Comparación (Diff)

| Importancia | Comando | Descripción |
|-------------|---------|-------------|
| 🔴 | `git diff` | Muestra cambios no staged |
| 🔴 | `git diff --staged` | Muestra cambios en staging (listos para commit) |
| 🟠 | `git diff <rama1>..<rama2>` | Compara dos ramas |
| 🟠 | `git diff <commit1> <commit2>` | Compara dos commits |
| 🟡 | `git diff --stat` | Resumen estadístico de los cambios |
| 🟡 | `git show <commit>` | Muestra los detalles de un commit específico |

---

## 10. ↩️ Deshacer Cambios

| Importancia | Comando | Descripción |
|-------------|---------|-------------|
| 🔴 | `git restore <archivo>` | Descarta cambios no staged de un archivo |
| 🔴 | `git restore --staged <archivo>` | Saca un archivo del staging area |
| 🟠 | `git revert <commit>` | Crea un commit que revierte otro (seguro) |
| 🟠 | `git reset --soft HEAD~1` | Deshace el último commit, mantiene cambios en staging |
| 🟠 | `git reset --mixed HEAD~1` | Deshace commit y saca los cambios de staging |
| 🟡 | `git reset --hard HEAD~1` | ⚠️ Deshace commit y **elimina** los cambios |
| 🟢 | `git reset --hard <commit>` | ⚠️ Regresa al estado exacto de un commit (destructivo) |

---

## 11. 🍒 Cherry-Pick

| Importancia | Comando | Descripción |
|-------------|---------|-------------|
| 🟠 | `git cherry-pick <commit>` | Aplica un commit específico en la rama actual |
| 🟡 | `git cherry-pick <c1>..<c2>` | Aplica un rango de commits |
| 🟡 | `git cherry-pick --no-commit <commit>` | Aplica cambios sin hacer commit automático |
| 🟡 | `git cherry-pick --abort` | Cancela un cherry-pick en conflicto |

---

## 12. 🗂️ Stash (Guardado Temporal)

| Importancia | Comando | Descripción |
|-------------|---------|-------------|
| 🟠 | `git stash` | Guarda cambios no commiteados temporalmente |
| 🟠 | `git stash pop` | Restaura el último stash y lo elimina |
| 🟠 | `git stash list` | Lista todos los stashes guardados |
| 🟡 | `git stash apply stash@{N}` | Aplica un stash específico sin eliminarlo |
| 🟡 | `git stash drop stash@{N}` | Elimina un stash específico |
| 🟡 | `git stash clear` | Elimina todos los stashes |
| 🟡 | `git stash push -m "descripción"` | Guarda stash con nombre descriptivo |
| 🟢 | `git stash branch <rama>` | Crea una rama a partir de un stash |

---

## 13. 🏷️ Tags (Etiquetas)

| Importancia | Comando | Descripción |
|-------------|---------|-------------|
| 🟠 | `git tag` | Lista todos los tags |
| 🟠 | `git tag v1.0.0` | Crea un tag ligero |
| 🟠 | `git tag -a v1.0.0 -m "Release 1.0"` | Crea un tag anotado con mensaje |
| 🟠 | `git push origin --tags` | Sube todos los tags al remoto |
| 🟡 | `git tag -d v1.0.0` | Elimina un tag local |
| 🟡 | `git push origin --delete v1.0.0` | Elimina un tag remoto |
| 🟡 | `git tag -a v1.0.0 <commit>` | Crea tag sobre un commit anterior |

---

## 14. 🔬 Búsqueda y Diagnóstico

| Importancia | Comando | Descripción |
|-------------|---------|-------------|
| 🟠 | `git blame <archivo>` | Muestra quién modificó cada línea de un archivo |
| 🟠 | `git bisect start` | Inicia búsqueda binaria de un bug |
| 🟡 | `git bisect good <commit>` | Marca un commit como bueno en bisect |
| 🟡 | `git bisect bad <commit>` | Marca un commit como malo en bisect |
| 🟡 | `git bisect reset` | Finaliza la sesión de bisect |
| 🟡 | `git grep "patrón"` | Busca texto en el contenido del repositorio |

---

## 15. 🧹 Mantenimiento y Limpieza

| Importancia | Comando | Descripción |
|-------------|---------|-------------|
| 🟠 | `git clean -fd` | Elimina archivos no rastreados y directorios |
| 🟡 | `git clean -n` | Muestra qué eliminaría `git clean` (dry-run) |
| 🟡 | `git gc` | Optimiza el repositorio (garbage collection) |
| 🟡 | `git prune` | Elimina objetos huérfanos del repositorio |
| 🟢 | `git reflog` | Historial de todos los movimientos de HEAD |
| 🟢 | `git reflog expire --expire=now --all` | Limpia el reflog |

---

## 16. 📦 Submódulos (Submodules)

| Importancia | Comando | Descripción |
|-------------|---------|-------------|
| 🟡 | `git submodule add <url>` | Añade un submódulo al repositorio |
| 🟡 | `git submodule init` | Inicializa los submódulos configurados |
| 🟡 | `git submodule update` | Actualiza los submódulos al commit referenciado |
| 🟢 | `git submodule update --init --recursive` | Init + update recursivo de todos los submódulos |
| 🟢 | `git submodule foreach git pull` | Ejecuta pull en cada submódulo |

---

## 17. 🔐 Buenas Prácticas

```bash
# ✅ Convención de mensajes de commit (Conventional Commits)
git commit -m "feat: agrega autenticación con OAuth"
git commit -m "fix: corrige error en validación de formulario"
git commit -m "docs: actualiza README con instrucciones de instalación"
git commit -m "refactor: simplifica lógica del módulo de pagos"
git commit -m "chore: actualiza dependencias a última versión"
```

### 📋 Flujo de trabajo recomendado (Git Flow simplificado)

```bash
# 1. Partir siempre desde main actualizado
git switch main
git pull origin main

# 2. Crear rama de feature
git switch -c feat/nombre-feature

# 3. Desarrollar, hacer commits atómicos
git add -p
git commit -m "feat: descripción clara del cambio"

# 4. Mantener la rama actualizada
git fetch origin
git rebase origin/main

# 5. Push y Pull Request
git push -u origin feat/nombre-feature
```

---

## 18. 🗺️ Mapa Mental de Comandos Esenciales

```
GIT
├── Configuración       → config
├── Iniciar             → init, clone
├── Guardar cambios     → add, commit, stash
├── Historial           → log, diff, show, blame
├── Ramas               → branch, switch, merge, rebase
├── Remotos             → remote, fetch, pull, push
├── Deshacer            → restore, revert, reset
├── Versiones           → tag
└── Avanzado            → bisect, cherry-pick, submodule, reflog
```

---

*📌 Referencia generada con Git 2.x+ · Última actualización: 2026*
