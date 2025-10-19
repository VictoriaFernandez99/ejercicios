# Git Avanzado

## Rebase: Reescribir Historia

### ¿Qué es Rebase?

`git rebase` reaplica commits encima de otra base. Es una alternativa a merge que produce un historial lineal.

**Merge:**

```
      A---B---C (feature)
     /         \
D---E---F---G---M (main)
```

**Rebase:**

```
D---E---F---G (main)
             \
              A'---B'---C' (feature)
```

### Rebase Básico

```bash
# Estando en feature branch
git checkout feature
git rebase main

# O de forma más directa
git rebase main feature
```

**Proceso:**

1. Git va al ancestro común de ambas branches
2. Guarda los diffs de cada commit de la branch actual
3. Resetea la branch actual a la misma que la base
4. Aplica cada cambio uno por uno

### Rebase Interactivo

El rebase interactivo te permite **modificar commits** antes de reaplicarlos.

```bash
# Rebase interactivo de los últimos N commits
git rebase -i HEAD~3

# Rebase interactivo desde un commit específico
git rebase -i abc1234

# Rebase interactivo desde main
git rebase -i main
```

**Editor que se abre:**

```
pick abc1234 Commit message 1
pick def5678 Commit message 2
pick ghi9012 Commit message 3

# Commands:
# p, pick = use commit
# r, reword = use commit, but edit the message
# e, edit = use commit, but stop for amending
# s, squash = use commit, but meld into previous commit
# f, fixup = like squash, but discard commit message
# d, drop = remove commit
```

### Casos de Uso de Rebase Interactivo

#### 1. Reordenar Commits

```
pick abc1234 Añadir feature A
pick def5678 Añadir feature B
pick ghi9012 Corregir feature A
```

Cambiar a:

```
pick abc1234 Añadir feature A
pick ghi9012 Corregir feature A
pick def5678 Añadir feature B
```

#### 2. Combinar Commits (Squash)

```
pick abc1234 Implementar login
squash def5678 Corregir typo en login
squash ghi9012 Añadir validación a login
```

Resultado: Un solo commit con todas las mejoras.

#### 3. Editar Mensaje de Commit

```
reword abc1234 Mensaje de commit malo
```

#### 4. Eliminar Commits

```
pick abc1234 Commit útil
drop def5678 Código experimental que no funcionó
pick ghi9012 Otro commit útil
```

#### 5. Dividir un Commit

```
edit abc1234 Commit grande con múltiples cambios
```

Cuando se detiene:

```bash
git reset HEAD^
git add archivo1.js
git commit -m "Part 1: ..."
git add archivo2.js
git commit -m "Part 2: ..."
git rebase --continue
```

### Resolver Conflictos en Rebase

```bash
# Durante rebase, si hay conflicto:
# 1. Git se detiene y muestra archivos en conflicto
git status

# 2. Resolver conflictos manualmente en los archivos

# 3. Marcar como resuelto
git add archivo-resuelto.js

# 4. Continuar rebase
git rebase --continue

# Si quieres saltar este commit
git rebase --skip

# Si quieres abortar todo
git rebase --abort
```

### Rebase vs Merge

| Aspecto | Rebase | Merge |
|---------|--------|-------|
| Historial | Lineal, limpio | Preserva historia real |
| Resolución de conflictos | Commit por commit | Una sola vez |
| Trazabilidad | Dificulta ver cuándo se integró | Claro cuándo se integró |
| Uso | Features privadas | Integración de features |
| Regla de oro | **No rebasear commits públicos** | Seguro siempre |

**Regla de Oro del Rebase:**
> ⚠️ NUNCA rebasees commits que ya has pusheado a un repositorio compartido

### Workflows con Rebase

**Opción 1: Rebase antes de merge**

```bash
# En feature branch
git fetch origin
git rebase origin/main

# Resolver conflictos si hay

# Push (puede necesitar force)
git push --force-with-lease

# Luego hacer merge (será fast-forward)
git checkout main
git merge feature
```

**Opción 2: Pull con rebase**

```bash
# En lugar de git pull (que hace merge)
git pull --rebase origin main

# O configurar como default
git config pull.rebase true
```

## Cherry-Pick: Aplicar Commits Selectivos

`git cherry-pick` aplica los cambios de commits específicos a tu branch actual.

### Uso Básico

```bash
# Aplicar un commit específico
git cherry-pick abc1234

# Aplicar múltiples commits
git cherry-pick abc1234 def5678 ghi9012

# Aplicar un rango de commits
git cherry-pick abc1234..ghi9012
```

**Escenario común:**

```
main:    A---B---C---D
               \
hotfix:         E---F (fix crítico que quieres en main)
```

```bash
git checkout main
git cherry-pick F
```

Resultado:

```
main:    A---B---C---D---F'
               \
hotfix:         E---F
```

### Opciones Útiles

```bash
# Cherry-pick sin auto-commit (revisar antes)
git cherry-pick --no-commit abc1234

# Cherry-pick manteniendo autor original
git cherry-pick abc1234 -x

# Cherry-pick solo añadiendo al staging (no commit)
git cherry-pick -n abc1234

# Continuar después de resolver conflictos
git cherry-pick --continue

# Abortar cherry-pick
git cherry-pick --abort
```

### Casos de Uso

1. **Hotfix a múltiples branches**: Fix aplicado a main, develop, release
2. **Feature parcial**: Solo algunos commits de una feature
3. **Recuperar commits**: De branches eliminadas (si tienes el SHA)
4. **Backport**: Llevar fixes a versiones antiguas

## Reset: Deshacer Cambios

`git reset` mueve el puntero de branch y opcionalmente modifica staging y working directory.

### Tres Modos de Reset

#### 1. Soft Reset

Mueve HEAD, **mantiene** staging y working directory.

```bash
git reset --soft HEAD~1
```

**Uso:** Deshacer commit pero mantener cambios staged para editar y recommitear.

#### 2. Mixed Reset (Default)

Mueve HEAD, **actualiza** staging, **mantiene** working directory.

```bash
git reset HEAD~1
# o
git reset --mixed HEAD~1
```

**Uso:** Deshacer commit y unstage cambios, pero mantener modificaciones en archivos.

#### 3. Hard Reset

Mueve HEAD, **resetea** staging y working directory.

```bash
git reset --hard HEAD~1
```

**⚠️ PELIGROSO:** Pierdes cambios no commiteados.

**Uso:** Descartar completamente commits y cambios.

### Ejemplos Comunes

```bash
# Deshacer último commit pero mantener cambios
git reset --soft HEAD~1

# Deshacer últimos 3 commits
git reset --soft HEAD~3

# Volver a un commit específico
git reset --hard abc1234

# Unstage un archivo
git reset HEAD archivo.txt

# Descartar todos los cambios locales
git reset --hard HEAD
```

### Reset vs Revert

| `git reset` | `git revert` |
|-------------|--------------|
| Reescribe historia | Crea nuevo commit |
| Peligroso en commits públicos | Seguro para commits públicos |
| Mueve puntero | Añade commit inverso |
| No deja rastro | Historial completo |

```bash
# Revert es más seguro para deshacer commits públicos
git revert abc1234

# Crea un nuevo commit que deshace los cambios de abc1234
```

## Reflog: Historia de Referencias

`git reflog` muestra un log de dónde han estado tus referencias (HEAD, branches).

```bash
# Ver reflog completo
git reflog

# Reflog de una branch específica
git reflog show main

# Reflog con timestamps
git reflog --date=relative
```

**Salida típica:**

```
abc1234 HEAD@{0}: commit: Add feature X
def5678 HEAD@{1}: checkout: moving from main to feature
ghi9012 HEAD@{2}: commit: Fix bug Y
```

### Recuperar Commits "Perdidos"

```bash
# Scenario: Hiciste reset --hard por error
git reset --hard HEAD~3  # ¡Ops! Perdiste 3 commits

# Recuperar con reflog
git reflog

# Encontrar el SHA antes del reset
# abc1234 HEAD@{1}: commit: Important work

# Volver a ese punto
git reset --hard abc1234
```

**Reflog solo guarda ~90 días** por defecto.

## Stash: Guardar Cambios Temporalmente

`git stash` guarda temporalmente modificaciones sin commitear.

### Uso Básico

```bash
# Stash cambios actuales
git stash

# O con mensaje descriptivo
git stash save "WIP: fixing authentication"

# Stash incluyendo archivos untracked
git stash -u

# Stash incluyendo archivos untracked e ignored
git stash -a
```

### Recuperar del Stash

```bash
# Ver lista de stashes
git stash list

# Aplicar stash más reciente (lo mantiene en stash)
git stash apply

# Aplicar y eliminar stash más reciente
git stash pop

# Aplicar un stash específico
git stash apply stash@{2}

# Ver contenido de un stash
git stash show stash@{0}
git stash show -p stash@{0}  # Con diff
```

### Gestionar Stashes

```bash
# Crear branch desde un stash
git stash branch nueva-branch stash@{0}

# Eliminar un stash
git stash drop stash@{0}

# Eliminar todos los stashes
git stash clear
```

### Casos de Uso

1. **Cambiar de branch rápidamente**: Tienes cambios sin commitear
2. **Probar algo sin commitear**: Experimento rápido
3. **Pull con cambios locales**: Stash, pull, pop
4. **Reorganizar trabajo**: Mover cambios a otra branch

## Bisect: Encontrar Bugs con Binary Search

`git bisect` usa búsqueda binaria para encontrar qué commit introdujo un bug.

```bash
# Iniciar bisect
git bisect start

# Marcar commit actual como malo
git bisect bad

# Marcar un commit anterior como bueno
git bisect good abc1234

# Git hace checkout a un commit en el medio
# Pruebas si el bug existe

# Si el bug existe:
git bisect bad

# Si no existe:
git bisect good

# Git continúa dividiendo hasta encontrar el commit culpable

# Terminar bisect
git bisect reset
```

### Bisect Automático

```bash
# Con script de test
git bisect start HEAD abc1234
git bisect run npm test

# Git automáticamente encuentra el primer commit con tests fallidos
```

## Comandos Avanzados Adicionales

### Filter-Branch y Filter-Repo

Reescribir historia completa (por ejemplo, eliminar archivo con secrets).

```bash
# ⚠️ Antiguo (deprecado, lento)
git filter-branch --tree-filter 'rm -f passwords.txt' HEAD

# ✅ Moderno (usa git-filter-repo)
git filter-repo --path passwords.txt --invert-paths
```

### ⚠️ Caso Especial: Credenciales Commiteadas

#### El Problema

Accidentalmente commiteaste y pusheaste credenciales, API keys, o secretos:

```bash
# Archivo .env commiteado por error
git add .env
git commit -m "Add configuration"
git push origin main
```

#### ❌ La Tentación: Reescribir Historia

Podrías pensar en usar `filter-repo` o `filter-branch` para eliminar el archivo de la historia:

```bash
# NO HAGAS ESTO como única solución
git filter-repo --path .env --invert-paths
git push --force origin main
```

#### ⚠️ Por Qué Esto NO es Suficiente

1. **El secreto ya está comprometido**: Cualquiera que haya cloneado el repo tiene el historial
2. **Caches de GitHub/GitLab**: Los commits pueden permanecer en cache
3. **Forks y clones**: No puedes controlar todas las copias
4. **Pull requests y referencias**: Pueden mantener el commit accesible
5. **Backups**: Los servicios mantienen backups históricos

**Una vez que un secreto está en Git público, está comprometido para siempre.**

#### ✅ La Solución Correcta

**1. ROTAR LA CREDENCIAL INMEDIATAMENTE**

Esto es lo **primero** y **más importante**:

```bash
# Ejemplos según el tipo de secreto:
- API Key → Revocar y generar nueva en el servicio
- Contraseña → Cambiar inmediatamente
- Token de acceso → Invalidar y crear nuevo
- Certificado → Revocar y emitir nuevo
- SSH Key → Eliminar la clave pública del servidor y generar nuevo par
```

**2. Prevenir que vuelva a ocurrir**

```bash
# Añadir a .gitignore
echo ".env" >> .gitignore
echo "secrets/" >> .gitignore
echo "credentials.json" >> .gitignore

# Commit el .gitignore actualizado
git add .gitignore
git commit -m "Añadir archivos sensibles a .gitignore"
```

**3. Usar herramientas de detección**

```bash
# Pre-commit hooks para detectar secretos
# Ejemplo con gitleaks
brew install gitleaks
gitleaks detect
```

### Worktree

Trabajar en múltiples branches simultáneamente.

```bash
# Crear worktree en otro directorio
git worktree add ../hotfix-dir hotfix

# Ahora puedes trabajar en ambos:
# ./  (main branch)
# ../hotfix-dir  (hotfix branch)

# Listar worktrees
git worktree list

# Eliminar worktree
git worktree remove ../hotfix-dir
```

### Archive

Crear archivo comprimido del proyecto.

```bash
# Crear zip del estado actual
git archive --format=zip HEAD > project.zip

# Crear tar.gz de un tag específico
git archive --format=tar.gz v1.0.0 > project-v1.0.0.tar.gz

# Solo ciertos paths
git archive HEAD src/ | gzip > src.tar.gz
```

### Blame

Ver quién modificó cada línea.

```bash
# Ver anotaciones de un archivo
git blame archivo.js

# Con email
git blame -e archivo.js

# Desde línea X a Y
git blame -L 10,20 archivo.js

# Ignorar whitespace changes
git blame -w archivo.js
```

### Submodules

Incluir otros repos como subdirectorios.

```bash
# Añadir submodule
git submodule add https://github.com/user/lib.git libs/lib

# Clonar repo con submodules
git clone --recursive https://github.com/user/project.git

# O si ya clonaste
git submodule init
git submodule update

# Actualizar todos los submodules
git submodule update --remote
```

## Configuración Avanzada

### Alias Útiles

```bash
# Alias para comandos comunes
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit

# Alias complejos
git config --global alias.lg "log --graph --oneline --all --decorate"
git config --global alias.unstage "reset HEAD --"
git config --global alias.last "log -1 HEAD"
git config --global alias.visual "log --graph --oneline --all"

# Uso
git st
git lg
```

### Hooks

Scripts que se ejecutan en eventos de Git.

Ubicación: `.git/hooks/`

Hooks comunes:

- `pre-commit`: Antes de commit (linting, tests)
- `commit-msg`: Validar mensaje de commit
- `pre-push`: Antes de push (tests, validación)
- `post-merge`: Después de merge

**Ejemplo: pre-commit**

```bash
#!/bin/sh
# .git/hooks/pre-commit

# Ejecutar linter
npm run lint

# Si falla, prevenir commit
if [ $? -ne 0 ]; then
    echo "Linting failed. Commit aborted."
    exit 1
fi
```

Hacer ejecutable:

```bash
chmod +x .git/hooks/pre-commit
```

## Trucos y Tips

### Ver Qué Cambió en un Merge

```bash
# Ver archivos cambiados en un merge commit
git show --stat abc1234

# Ver diff completo de un merge
git show abc1234
```

### Encontrar Commits que Modificaron un Archivo

```bash
git log --follow -- archivo.txt
```

### Ver Commits de un Autor

```bash
git log --author="John Doe"
```

### Buscar en el Historial

```bash
# Buscar commits que añadieron/eliminaron un string
git log -S "function login"

# Buscar en mensajes de commit
git log --grep="fix bug"
```

### Rehacer Último Commit

```bash
# Añadir más cambios al último commit
git add archivo-olvidado.txt
git commit --amend --no-edit

# Cambiar mensaje del último commit
git commit --amend -m "Nuevo mensaje"
```

## Buenas Prácticas Avanzadas

1. **Rebase local, merge público**: Usa rebase para tu trabajo local, merge para integrar a branches compartidas
2. **Force push con cuidado**: Usa `--force-with-lease` en lugar de `--force`
3. **Mantén commits atómicos**: Un cambio lógico por commit
4. **Usa rebase interactivo**: Limpia tu historia antes de PR
5. **Confía en reflog**: Es tu red de seguridad
6. **Stash frecuentemente**: Mejor stash que commit temporal
7. **Aprende bisect**: Invaluable para encontrar bugs
8. **Usa hooks**: Automatiza validaciones

## Recursos para Profundizar

- **Pro Git Book**: <https://git-scm.com/book/en/v2>
- **Git Reference**: <https://git-scm.com/docs>
- **Learn Git Branching**: <https://learngitbranching.js.org/>
- **Oh Shit, Git!?!**: <https://ohshitgit.com/>
