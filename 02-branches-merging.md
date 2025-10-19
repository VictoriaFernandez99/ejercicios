# Branches y Merging

## ¿Qué es una Branch?

Una **branch** (rama) en Git es simplemente un **puntero móvil** a un commit. La branch por defecto en Git es `main` (o `master` en repositorios más antiguos).

```
      A---B---C (main)
```

Cuando creas una nueva branch, Git crea un nuevo puntero que puedes mover independientemente:

```
      A---B---C (main)
           \
            D (feature)
```

## ¿Por Qué Usar Branches?

- **Desarrollo paralelo**: Trabaja en múltiples features simultáneamente
- **Experimentación segura**: Prueba ideas sin afectar el código principal
- **Organización**: Separa features, bugfixes, releases, etc.
- **Colaboración**: Cada desarrollador puede trabajar en su propia branch
- **Code review**: Facilita la revisión antes de integrar cambios

## Comandos de Branches

### Crear Branches

```bash
# Crear una nueva branch
git branch nombre-branch

# Crear y cambiar a la nueva branch
git checkout -b nombre-branch

# O con el comando más moderno
git switch -c nombre-branch
```

### Navegar entre Branches

```bash
# Cambiar a una branch existente
git checkout nombre-branch

# O con el comando más moderno
git switch nombre-branch

# Volver a la branch anterior
git switch -
```

### Listar Branches

```bash
# Listar branches locales
git branch

# Listar todas las branches (incluyendo remotas)
git branch -a

# Listar con información adicional
git branch -v

# Listar branches mergeadas a la actual
git branch --merged

# Listar branches no mergeadas
git branch --no-merged
```

### Eliminar Branches

```bash
# Eliminar branch (solo si está mergeada)
git branch -d nombre-branch

# Forzar eliminación (incluso si no está mergeada)
git branch -D nombre-branch

# Eliminar branch remota
git push origin --delete nombre-branch
```

## Merging: Integrando Cambios

### Fast-Forward Merge

Ocurre cuando no hay commits divergentes. Git simplemente mueve el puntero hacia adelante.

```
Antes:
      A---B---C (main)
           \
            D---E (feature)

Comando:
git checkout main
git merge feature

Después:
      A---B---C---D---E (main, feature)
```

```bash
# Fast-forward merge (si es posible)
git merge nombre-branch

# Forzar fast-forward (falla si no es posible)
git merge --ff-only nombre-branch

# Prevenir fast-forward (siempre crea merge commit)
git merge --no-ff nombre-branch
```

### Three-Way Merge

Cuando las historias han divergido, Git crea un **merge commit** con dos padres.

```
Antes:
      A---B---C---D (main)
           \
            E---F (feature)

Comando:
git checkout main
git merge feature

Después:
      A---B---C---D---G (main)
           \         /
            E---F--- (feature)
```

## Resolución de Conflictos

Los conflictos ocurren cuando dos branches modifican las mismas líneas de código.

### Proceso de Resolución

1. **Git detecta el conflicto** durante el merge
2. **Git marca los archivos en conflicto**
3. **Tú resuelves manualmente** los conflictos
4. **Marcas como resuelto** con `git add`
5. **Completas el merge** con `git commit`

### Ejemplo de Conflicto

Cuando hay un conflicto, Git marca el archivo así:

```javascript
function suma(a, b) {
<<<<<<< HEAD
  return a + b;
=======
  return Number(a) + Number(b);
>>>>>>> feature-validacion
}
```

- `<<<<<<< HEAD`: Inicio de la versión en tu branch actual
- `=======`: Separador entre las dos versiones
- `>>>>>>> feature-validacion`: Final de la versión de la branch que estás mergeando

### Comandos para Conflictos

```bash
# Ver archivos en conflicto
git status

# Ver diferencias del conflicto
git diff

# Aceptar "nuestra" versión (current branch)
git checkout --ours archivo.txt

# Aceptar "su" versión (branch being merged)
git checkout --theirs archivo.txt

# Usar herramienta visual de merge
git mergetool

# Abortar el merge
git merge --abort
```

### Resolución Manual

1. Abre el archivo en conflicto
2. Busca los marcadores `<<<<<<<`, `=======`, `>>>>>>>`
3. Decide qué código mantener (puede ser uno, otro, o ambos combinados)
4. Elimina los marcadores
5. Guarda el archivo
6. Añade el archivo resuelto: `git add archivo.txt`
7. Completa el merge: `git commit`

## Estrategias de Branching

### Git Flow

Modelo clásico con branches bien definidas:

- **main**: Código en producción
- **develop**: Integración de features
- **feature/***: Nuevas funcionalidades
- **release/***: Preparación de releases
- **hotfix/***: Correcciones urgentes en producción

```
main ────────────────────────────── (v1.0)
      \                           /
develop ───────────────────────────
         \            \          /
          feature-1    feature-2
```

### GitHub Flow

Modelo simplificado:

- **main**: Siempre deployable
- **feature branches**: Para cualquier cambio
- **Pull Requests**: Para code review
- **Deploy**: Desde main

```
main ─────M───────M──────M─────
       \  /    \  /    \  /
        F1      F2      F3
```

### Trunk-Based Development

- Una sola branch principal (trunk/main)
- Branches de feature de vida muy corta (< 1 día)
- Integración continua
- Feature flags para funcionalidades incompletas

## Comandos Avanzados de Merge

### Merge con Estrategias Específicas

```bash
# Usar estrategia recursiva con preferencia a nuestra versión
git merge -s recursive -X ours feature

# Usar estrategia recursiva con preferencia a su versión
git merge -s recursive -X theirs feature

# Merge sin auto-commit
git merge --no-commit feature

# Ver qué cambiaría el merge sin hacerlo
git merge --no-commit --no-ff feature
git diff --cached
git merge --abort
```

### Ver Historial de Merges

```bash
# Log con gráfico visual
git log --graph --oneline --all

# Ver de dónde vienen los commits
git log --first-parent

# Ver solo merge commits
git log --merges

# Ver commits que no son merges
git log --no-merges
```

## Comparación de Branches

```bash
# Ver commits en branch1 que no están en branch2
git log branch2..branch1

# Ver diferencias entre dos branches
git diff branch1..branch2

# Ver archivos que difieren entre branches
git diff --name-only branch1 branch2

# Ver qué cambiaría un merge
git diff $(git merge-base branch1 branch2) branch1
```

## Buenas Prácticas

1. **Nombres descriptivos**: `feature/login`, `bugfix/auth-error`, `hotfix/critical-bug`
2. **Branches de vida corta**: Integra frecuentemente para evitar merge hell
3. **Un propósito por branch**: Cada branch debe tener un objetivo claro
4. **Actualiza regularmente**: Merge main a tu feature branch frecuentemente
5. **Limpia branches viejas**: Elimina branches ya mergeadas
6. **Commits antes de cambiar**: Commitea o stashea cambios antes de switch

## Conceptos Importantes

### HEAD

`HEAD` es un puntero especial que indica dónde estás actualmente:

```bash
# Ver dónde apunta HEAD
cat .git/HEAD

# Normalmente apunta a una branch
ref: refs/heads/main

# Ver el commit actual
git rev-parse HEAD
```

### Detached HEAD

Ocurre cuando `HEAD` apunta directamente a un commit en lugar de a una branch:

```bash
# Checkout a un commit específico
git checkout abc1234

# Ahora estás en "detached HEAD state"
# Cualquier commit que hagas no pertenecerá a ninguna branch
```

Para salir:

```bash
# Crear una branch desde aquí
git switch -c nueva-branch

# O volver a una branch existente
git switch main
```
