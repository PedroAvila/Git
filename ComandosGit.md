# Comandos Git

Chuleta personal de comandos Git, organizada por tema y con una breve descripción de para qué sirve cada uno.

> Nota: en muchos ejemplos aparece `master` como nombre de rama principal. Los repositorios nuevos de GitHub usan `main` por defecto — usa el nombre que corresponda a tu repo.

## Índice

0. [Configuración inicial](#0-configuración-inicial)
1. [Empezar](#1-empezar)
2. [Flujo básico del día a día](#2-flujo-básico-del-día-a-día)
3. [Formas de `git add`](#3-formas-de-git-add)
4. [Ramas](#4-ramas)
5. [Trabajo con el remoto](#5-trabajo-con-el-remoto)
6. [Deshacer cambios](#6-deshacer-cambios)
7. [Stash (guardar trabajo a medias)](#7-stash-guardar-trabajo-a-medias)
8. [Rebase](#8-rebase)
9. [Tags / versiones](#9-tags--versiones)
10. [Recetas paso a paso](#10-recetas-paso-a-paso)

---

## 0. Configuración inicial

| Comando | Para qué sirve |
|---|---|
| `git config --global user.name "Nombre"` | Define el nombre que aparecerá en tus commits. |
| `git config --global user.email "correo@ejemplo.com"` | Define el email que aparecerá en tus commits. |
| `git config --global init.defaultBranch main` | Hace que los repos nuevos (`git init`) usen `main` en vez de `master` por defecto. |
| `git config --list` | Muestra toda la configuración activa (global y del repo). |
| `git config --global alias.<alias> "<comando>"` | Crea un atajo propio, ej. `git config --global alias.st status` para poder escribir `git st`. |

> `.gitignore`: no es un comando, es un archivo en la raíz del repo donde listás patrones de archivos/carpetas que Git debe ignorar (ej. `node_modules/`, `.env`).
>
> `git rm --cached <archivo>` — deja de rastrear un archivo sin borrarlo del disco (útil cuando algo ya se commiteó por error y ahora querés agregarlo al `.gitignore`).

## 1. Empezar

| Comando | Para qué sirve |
|---|---|
| `git init` | Crea un repositorio Git nuevo en la carpeta actual. |
| `git clone <url>` | Descarga (clona) un proyecto ya existente desde un repositorio remoto. |
| `git remote add origin <url>` | Conecta el repositorio local con uno remoto (por ejemplo, uno creado en GitHub) bajo el nombre `origin`. |

## 2. Flujo básico del día a día

| Comando | Para qué sirve |
|---|---|
| `git status` | Muestra qué archivos se modificaron y cuáles están en el área de staging (listos para commit). |
| `git add <archivo>` | Pone un archivo en el "escenario" (staging), listo para incluirse en el próximo commit. |
| `git commit -m "Mensaje"` | Guarda en el historial los cambios que están en staging, con un mensaje descriptivo. |
| `git commit -am "Mensaje"` | Agrega (solo archivos ya rastreados) y hace commit en un solo paso. |
| `git push` | Sube los commits locales al repositorio remoto. |
| `git pull` | Descarga y combina los cambios del repositorio remoto en la rama actual. |
| `git log` | Muestra el historial de commits. |
| `git log --oneline --graph --all --decorate` | Historial compacto con gráfico de ramas, útil para ver todo el árbol de un vistazo. |
| `git log -p <archivo>` | Historial de commits de un archivo puntual, mostrando el diff de cada uno. |
| `git log --author="Nombre"` | Filtra el historial por autor. |
| `git diff` | Muestra los cambios en el directorio de trabajo que todavía NO están en staging. |
| `git diff --staged` | Muestra los cambios que están en staging y se incluirán en el próximo commit. |
| `git show <hash>` | Muestra un commit puntual: mensaje, autor y diff completo. |
| `git blame <archivo>` | Muestra quién modificó cada línea de un archivo y en qué commit. |
| `git commit --amend` | Corrige el último commit (mensaje y/o contenido). Evitar si ese commit ya se subió con `push` a un remoto compartido. |

## 3. Formas de `git add`

| Comando | Para qué sirve |
|---|---|
| `git add --all` | Agrega todos los archivos nuevos y modificados del proyecto. |
| `git add .` | Agrega todos los archivos dentro de la carpeta actual (y subcarpetas). |
| `git add <archivo1> <archivo2>` | Agrega solo los archivos que se listen explícitamente. |
| `git add *.txt` | Agrega todos los `.txt` del directorio actual (el shell expande el patrón). |
| `git add "*.txt"` | Agrega todos los `.txt` de TODO el proyecto (las comillas evitan que el shell expanda el patrón y dejan que Git lo aplique de forma recursiva). |
| `git add pdfs/` | Agrega todos los archivos dentro de la carpeta `pdfs/`. |
| `git add pdfs/*.pdf` | Agrega solo los PDF dentro de la carpeta `pdfs/`. |

## 4. Ramas

| Comando | Para qué sirve |
|---|---|
| `git branch` | Lista las ramas locales. |
| `git branch -v` | Lista las ramas con el último commit de cada una. |
| `git branch -a` | Lista todas las ramas, incluyendo las remotas. |
| `git branch <rama>` | Crea una nueva rama sin moverse a ella. |
| `git branch -D <rama>` | Borra una rama local (forzado). |
| `git checkout <rama>` | Cambia a la rama indicada. |
| `git checkout -b <rama>` | Crea una nueva rama y se mueve a ella en un solo paso. |
| `git checkout <hash>` | Mueve el HEAD a un commit específico (útil para inspeccionar un estado pasado). |
| `git switch <rama>` | Cambia a la rama indicada (sintaxis moderna, equivalente a `checkout <rama>`). |
| `git switch -c <rama>` | Crea una nueva rama y se mueve a ella (equivalente a `checkout -b <rama>`). |
| `git branch -d <rama>` | Borra una rama local de forma segura (falla si tiene cambios sin fusionar; para forzar, usar `-D`). |
| `git branch -m <nuevo-nombre>` | Renombra la rama actual. |
| `git diff <rama1> <rama2>` | Compara las diferencias entre dos ramas. |
| `git merge <rama>` | Fusiona la rama indicada en la rama actual (hay que estar parado en la rama destino, ej. `master`). |
| `git merge --abort` | Cancela un merge en curso que quedó con conflictos, volviendo al estado previo. |

## 5. Trabajo con el remoto

| Comando | Para qué sirve |
|---|---|
| `git remote -v` | Muestra las URLs (fetch/push) a las que apunta cada remoto configurado. |
| `git remote set-url origin <url>` | Cambia la URL del remoto `origin` (ej. al migrar de HTTPS a SSH). |
| `git fetch` | Descarga las referencias y commits del remoto sin fusionarlos (a diferencia de `pull`). |
| `git fetch --all --prune` | Descarga de todos los remotos y limpia referencias a ramas ya borradas. |
| `git pull --rebase` | Descarga y reaplica tus commits locales encima de los nuevos, evitando un commit de merge. |
| `git push origin <rama>` | Sube los cambios de una rama específica al remoto. |
| `git push -u origin master` | Sube la rama y además la vincula como upstream, para poder usar `git push`/`git pull` sin argumentos después. |
| `git push --force-with-lease` | Fuerza un push (típico tras un rebase o amend) pero aborta si alguien más subió cambios que no tenés localmente — más seguro que `--force`. |
| `git push origin :<rama>` | Borra una rama en el remoto. |
| `git remote prune origin` | Limpia las referencias locales a ramas remotas que ya fueron borradas en GitHub. |
| `git clone --depth 1 <url>` | Clona solo el último commit (clon superficial), útil para repos grandes cuando no hace falta el historial completo. |

## 6. Deshacer cambios

| Comando | Para qué sirve |
|---|---|
| `git checkout -- .` | Revierte todos los cambios no confirmados en el directorio de trabajo. |
| `git checkout -- <archivo>` | Revierte los cambios de un archivo puntual, dejándolo como estaba en el último commit. |
| `git restore <archivo>` | Sintaxis moderna equivalente a `checkout -- <archivo>`: descarta los cambios locales de ese archivo. |
| `git restore --staged <archivo>` | Saca un archivo del staging sin tocar sus cambios en el directorio de trabajo (equivalente a `reset HEAD <archivo>`). |
| `git reset HEAD^` | Deshace el último commit pero conserva los cambios en el directorio de trabajo (no se pierde nada). |
| `git reset --soft HEAD~1` | Deshace el último commit, conserva los cambios en staging (listos para volver a commitear). |
| `git reset --mixed HEAD~1` | Deshace el último commit y saca los cambios de staging, pero los conserva en el directorio de trabajo (comportamiento por defecto). |
| `git reset --hard HEAD~1` | Deshace el último commit y descarta los cambios por completo. Irreversible salvo por `reflog`. |
| `git revert <hash>` | Crea un commit nuevo que deshace los cambios de `<hash>`, sin reescribir el historial. Es la forma segura de deshacer algo que ya se subió a un remoto compartido. |
| `git reflog` | Muestra el historial de movimientos de HEAD (commits, resets, checkouts), permitiendo recuperar commits "perdidos" tras un `reset --hard` o un rebase. |
| `git clean -n -fd` | Simula el borrado de archivos no rastreados (quitar `-n` para borrarlos de verdad). |

## 7. Stash (guardar trabajo a medias)

| Comando | Para qué sirve |
|---|---|
| `git stash` | Guarda temporalmente los cambios sin commitear, dejando el directorio de trabajo limpio. |
| `git stash -u` | Igual que `git stash`, pero incluyendo también archivos nuevos sin rastrear (típico antes de un `git pull`). |
| `git stash push -m "mensaje"` | Guarda un stash con un mensaje descriptivo, para identificarlo más fácil en la lista. |
| `git stash list` | Muestra los trabajos guardados en el stash. |
| `git stash show -p stash@{0}` | Muestra el diff completo de un stash puntual. |
| `git stash pop` | Recupera lo último guardado en el stash, lo aplica y lo elimina de la lista. |
| `git stash apply` | Aplica lo último guardado en el stash pero sin eliminarlo de la lista (útil para aplicarlo en varias ramas). |
| `git stash drop` | Elimina un stash puntual sin aplicarlo. |
| `git stash clear` | Elimina todos los stashes guardados. |

## 8. Rebase

| Comando | Para qué sirve |
|---|---|
| `git rebase master` | Reaplica los commits de la rama actual sobre el último estado de `master`. |
| `git rebase -i HEAD~4` | Rebase interactivo de los últimos 4 commits (permite reordenar, unir o editar commits). |
| `git rebase --continue` | Continúa el rebase después de resolver un conflicto o de terminar de separar dos commits. |
| `git rebase --abort` | Cancela el rebase en curso y vuelve al estado anterior a iniciarlo. |
| `git cherry-pick <hash>` | Aplica un commit puntual de otra rama sobre la rama actual, sin traer el resto de su historial. |

## 9. Tags / versiones

| Comando | Para qué sirve |
|---|---|
| `git tag -a v1-0-0 -m "Versión 1 - Lista para producción"` | Crea un tag anotado para marcar una versión del proyecto. |
| `git tag` | Lista todos los tags del repositorio. |
| `git tag -d <tag>` | Borra un tag local. |
| `git push origin :refs/tags/<tag>` | Borra un tag en el remoto. |
| `git push --tags` | Sube los tags al repositorio remoto. |
| `git describe --tags` | Muestra el tag más cercano al commit actual, útil para saber "qué versión soy" en un estado intermedio. |

---

## 10. Recetas paso a paso

### Subir una carpeta a un repositorio nuevo de GitHub

```
git init                          # Dentro de la carpeta del proyecto
git add .                         # Agregar todo
git commit -m "Mensaje"
git remote add origin <url>       # URL del repositorio en GitHub
git push -u origin master
```

### Flujo de rama por usuario (feature branch)

```
git fetch
git branch -a                     # Ver todas las ramas disponibles
git checkout -b rama-usuario      # Crear y moverse a la rama de trabajo
# ... hacer cambios, add, commit ...
git push origin rama-usuario      # Subir la rama al remoto

# Cuando el trabajo está listo para integrarse:
git checkout master
git merge rama-usuario
git push
```

### Sincronizar con el equipo teniendo cambios sin commitear

```
git stash -u                      # Guardar tus cambios (incluye archivos nuevos)
git pull                          # Descargar los cambios de los demás
git stash pop                     # Recuperar y combinar tus cambios
```

### Resolver un conflicto de merge

```
git pull                          # O git merge <rama>
# Git marca los archivos en conflicto con <<<<<<<, =======, >>>>>>>
# Editar cada archivo y decidir qué contenido queda
git add <archivos-resueltos>
git commit                        # Termina el merge con un commit
# Si te arrepentís antes de terminar: git merge --abort
```

### Hice cambios en la rama equivocada

```
git stash                         # Guardar los cambios sin commitear
git switch rama-correcta          # Moverse a la rama donde debían ir
git stash pop                     # Aplicar los cambios ahí
```

### "La cagué, quiero volver atrás"

```
git reflog                        # Ver el historial de movimientos de HEAD
git reset --hard <hash>           # Volver al commit deseado (el que se veía en el reflog)
```
