# Trabajo Remoto con Git

## Conceptos Fundamentales

### ¿Qué es un Repositorio Remoto?

Un **repositorio remoto** es una versión de tu proyecto alojada en Internet o en alguna red. Puedes tener varios remotos, cada uno con permisos de lectura o escritura.

Los servicios más populares:

- **GitHub**: Líder en open source
- **GitLab**: Open source, self-hosted
- **Bitbucket**: Integrado con Atlassian
- **Azure DevOps**: Integrado con Microsoft

### Remote Tracking Branches

Son referencias locales al estado de las branches remotas. Siguen el formato:

```
<remote>/<branch>
```

Por ejemplo: `origin/main`, `origin/feature/login`

```
Local:     A---B---C---D (main)

Remote:    A---B---C---E (origin/main)
```

## Comandos Básicos de Remotos

### Ver Remotos Configurados

```bash
# Listar remotos
git remote

# Listar con URLs
git remote -v

# Ver información detallada de un remoto
git remote show origin
```

### Añadir Remotos

```bash
# Añadir un nuevo remoto
git remote add <nombre> <url>

# Ejemplo
git remote add origin https://github.com/usuario/repo.git

# Añadir otro remoto (útil para forks)
git remote add upstream https://github.com/original/repo.git
```

### Cambiar y Eliminar Remotos

```bash
# Cambiar URL de un remoto
git remote set-url origin https://github.com/nuevo-usuario/repo.git

# Renombrar un remoto
git remote rename origin upstream

# Eliminar un remoto
git remote remove origin
```

## Clone: Obtener un Repositorio

`git clone` crea una copia local de un repositorio remoto.

```bash
# Clonar un repositorio
git clone https://github.com/usuario/repo.git

# Clonar en un directorio específico
git clone https://github.com/usuario/repo.git mi-carpeta

# Clonar una branch específica
git clone -b develop https://github.com/usuario/repo.git

# Clonar con shallow history (solo últimos N commits)
git clone --depth 1 https://github.com/usuario/repo.git
```

**Lo que hace clone:**

1. Crea un directorio con el nombre del repo
2. Inicializa `.git` dentro
3. Descarga todos los datos del repo
4. Crea un remoto llamado `origin`
5. Hace checkout de la branch principal

## Fetch: Descargar Cambios

`git fetch` descarga objetos y refs de otro repositorio **sin mergear** nada.

```bash
# Fetch del remoto por defecto (origin)
git fetch

# Fetch de un remoto específico
git fetch origin

# Fetch de una branch específica
git fetch origin main

# Fetch de todos los remotos
git fetch --all

# Fetch y eliminar refs que ya no existen en el remoto
git fetch --prune
```

**Después de fetch:**

```bash
# Ver qué cambios llegaron
git log origin/main

# Ver diferencias
git diff main origin/main

# Mergear los cambios manualmente
git merge origin/main
```

**Cuándo usar fetch:**

- Quieres ver qué cambios hay sin afectar tu trabajo
- Necesitas revisar antes de integrar
- Estás trabajando en algo y no quieres mergear todavía

## Pull: Descargar y Mergear

`git pull` = `git fetch` + `git merge`

```bash
# Pull de la branch actual desde su remoto configurado
git pull

# Pull de un remoto y branch específicos
git pull origin main

# Pull con rebase en lugar de merge
git pull --rebase

# Pull que solo funciona con fast-forward
git pull --ff-only
```

### Pull vs Fetch

| `git fetch` | `git pull` |
|-------------|------------|
| Solo descarga | Descarga + integra |
| No modifica tu código | Puede causar conflictos |
| Seguro | Puede ser disruptivo |
| Requiere merge manual | Mergea automáticamente |

**Buena práctica**: Usa `fetch` primero para ver qué cambió, luego decide si hacer `merge` o `rebase`.

## Push: Enviar Cambios

`git push` sube tus commits locales al repositorio remoto.

```bash
# Push de la branch actual
git push

# Push con especificación explícita
git push origin main

# Push y configurar upstream (-u)
git push -u origin feature/nueva

# Push de todas las branches
git push --all

# Push de tags
git push --tags

# Push forzado (¡PELIGROSO!)
git push --force

# Push forzado más seguro
git push --force-with-lease
```

### Upstream Branch

Cuando haces push con `-u`, configuras la "upstream branch":

```bash
git push -u origin feature/login
```

Esto permite que después simplemente uses:

```bash
git push
git pull
```

Sin especificar remoto ni branch.

Ver upstream configurado:

```bash
git branch -vv
```

### Push Rechazado

Si alguien más ha pusheado cambios antes que tú:

```
! [rejected]        main -> main (fetch first)
error: failed to push some refs
```

**Solución:**

```bash
# 1. Fetch los cambios
git fetch origin

# 2. Mergea o rebasea
git merge origin/main
# o
git rebase origin/main

# 3. Push nuevamente
git push
```

## Workflows Comunes

### Workflow Básico (Solo)

```bash
# 1. Hacer cambios locales
git add .
git commit -m "Implementar feature X"

# 2. Subir cambios
git push origin main
```

### Workflow Colaborativo

```bash
# 1. Actualizar tu main local
git checkout main
git pull origin main

# 2. Crear branch de feature
git checkout -b feature/nueva-funcionalidad

# 3. Trabajar y commitear
git add .
git commit -m "Añadir funcionalidad"

# 4. Push de tu branch
git push -u origin feature/nueva-funcionalidad

# 5. Crear Pull Request en GitHub/GitLab
# (Se hace en la web)

# 6. Después de merge, actualizar local
git checkout main
git pull origin main

# 7. Eliminar branch local
git branch -d feature/nueva-funcionalidad
```

### Mantener Branch Actualizada

Mientras trabajas en una feature branch por varios días:

```bash
# Opción 1: Merge periódico de main
git checkout feature/mi-feature
git fetch origin
git merge origin/main

# Opción 2: Rebase periódico
git checkout feature/mi-feature
git fetch origin
git rebase origin/main

# Después push (puede necesitar force si rebaseaste)
git push --force-with-lease
```

## Tracking Branches

### Configurar Tracking

```bash
# Al hacer push por primera vez
git push -u origin feature/nueva

# Configurar tracking de branch existente
git branch --set-upstream-to=origin/main main

# O más corto
git branch -u origin/main
```

### Ver Tracking Status

```bash
# Ver todas las branches con su tracking
git branch -vv

# Resultado:
# * main    abc1234 [origin/main: ahead 2] Latest commit
#   feature def5678 [origin/feature: behind 1] Feature work
```

- **ahead**: Tienes commits que el remoto no tiene (necesitas push)
- **behind**: El remoto tiene commits que tú no tienes (necesitas pull)
- **diverged**: Ambos tienen commits diferentes

## Trabajar con Forks

### Configurar Fork

```bash
# 1. Clonar tu fork
git clone https://github.com/tu-usuario/proyecto.git

# 2. Añadir repositorio original como upstream
git remote add upstream https://github.com/usuario-original/proyecto.git

# 3. Verificar remotos
git remote -v
# origin    https://github.com/tu-usuario/proyecto.git (fetch)
# origin    https://github.com/tu-usuario/proyecto.git (push)
# upstream  https://github.com/usuario-original/proyecto.git (fetch)
# upstream  https://github.com/usuario-original/proyecto.git (push)
```

### Mantener Fork Actualizado

```bash
# 1. Fetch del upstream
git fetch upstream

# 2. Checkout a tu main
git checkout main

# 3. Merge cambios de upstream
git merge upstream/main

# 4. Push a tu fork
git push origin main
```

### Workflow con Fork

```bash
# 1. Actualizar desde upstream
git fetch upstream
git checkout main
git merge upstream/main

# 2. Crear branch para tu contribución
git checkout -b fix/bug-123

# 3. Hacer cambios y commit
git add .
git commit -m "Fix bug #123"

# 4. Push a tu fork
git push -u origin fix/bug-123

# 5. Crear Pull Request desde tu fork al repo original
```

## Resolución de Problemas Comunes

### "Your branch has diverged"

```bash
# Ver qué pasó
git status
git log --oneline --graph --all

# Opción 1: Merge
git pull

# Opción 2: Rebase
git pull --rebase

# Opción 3: Reset si tus cambios locales no importan
git reset --hard origin/main
```

### Push Rechazado por Historial No-linear

Si reescribiste historia (rebase, amend):

```bash
# Verificar diferencias
git log origin/main..main
git log main..origin/main

# Si estás seguro, force push
git push --force-with-lease origin main
```

**⚠️ NUNCA hagas force push a main/develop en proyectos colaborativos**

### Credential Management

```bash
# Usar credential helper (cache por 15 minutos)
git config --global credential.helper cache

# Cache por 1 hora
git config --global credential.helper 'cache --timeout=3600'

# Usar store (guarda en disco sin cifrar - ¡cuidado!)
git config --global credential.helper store

# En macOS, usar keychain
git config --global credential.helper osxkeychain
```

O mejor aún, usar **SSH keys** o **Personal Access Tokens**.

## SSH vs HTTPS

### HTTPS

```bash
git clone https://github.com/usuario/repo.git
```

- ✅ Fácil de configurar
- ✅ Funciona en cualquier red
- ❌ Requiere autenticación frecuente

### SSH

```bash
git clone git@github.com:usuario/repo.git
```

- ✅ No requiere password después de configurar
- ✅ Más seguro
- ❌ Requiere configuración inicial de keys
- ❌ Puede bloquearse en algunas redes

### Cambiar de HTTPS a SSH

```bash
# Ver URL actual
git remote -v

# Cambiar a SSH
git remote set-url origin git@github.com:usuario/repo.git
```

## Comandos Avanzados

### Fetch Específico

```bash
# Fetch solo una branch específica
git fetch origin main:refs/remotes/origin/main

# Fetch refs específicos
git fetch origin refs/heads/*:refs/remotes/origin/*
```

### Push Específico

```bash
# Push branch local con nombre diferente en remoto
git push origin local-branch:remote-branch

# Eliminar branch remota
git push origin --delete feature/vieja
git push origin :feature/vieja  # Sintaxis alternativa

# Push todos los tags
git push --tags

# Push un tag específico
git push origin v1.0.0
```

### Refspec

Define el mapeo entre refs remotas y locales:

```bash
# Ver refspecs configurados
git config --get-all remote.origin.fetch

# Típicamente:
# +refs/heads/*:refs/remotes/origin/*

# Añadir refspec custom
git config --add remote.origin.fetch '+refs/pull/*/head:refs/remotes/origin/pr/*'
```

## Buenas Prácticas

1. **Pull antes de Push**: Siempre actualiza antes de subir cambios
2. **Push frecuentemente**: No acumules muchos commits sin pushear
3. **No force push en branches compartidas**
4. **Usa --force-with-lease**: Más seguro que --force
5. **Configura upstream branches**: Usa `-u` en el primer push
6. **Fetch regularmente**: Mantente al día con los cambios del equipo
7. **Usa branches para features**: No trabajes directamente en main
8. **Limpia branches remotas obsoletas**: `git fetch --prune`

## Verificación y Troubleshooting

```bash
# Ver qué se enviaría en un push
git push --dry-run

# Ver qué haría un pull
git fetch
git log HEAD..origin/main

# Ver estado de tracking
git branch -vv

# Ver todos los remotes y sus branches
git remote show origin

# Ver objetos que llegarían con fetch
git fetch --dry-run --verbose
```
