# Conceptos Básicos de Git

## Instalación de Git

**Linux (Debian/Ubuntu):**

```bash
sudo apt-get install git
```

**macOS:**

```bash
brew install git
# O descargar desde: https://git-scm.com/download/mac
```

**Windows:**
Descargar desde: <https://git-scm.com/download/win>

Verificar instalación:

```bash
git --version
```

## ¿Qué es Git?

Git es un **sistema de control de versiones distribuido** diseñado para rastrear cambios en archivos y coordinar el trabajo entre múltiples personas. A diferencia de sistemas centralizados, cada desarrollador tiene una copia completa del historial del proyecto.

## Los Tres Estados de Git

Git tiene tres estados principales en los que pueden estar tus archivos:

1. **Modified (Modificado)**: Has cambiado el archivo pero no lo has confirmado en tu base de datos local
2. **Staged (Preparado)**: Has marcado un archivo modificado en su versión actual para que vaya en tu próximo commit
3. **Committed (Confirmado)**: Los datos están almacenados de forma segura en tu base de datos local

Esto nos lleva a las tres secciones principales de un proyecto Git:

- **Working Directory**: Copia de una versión del proyecto donde trabajas
- **Staging Area**: Área intermedia donde preparas los cambios para el próximo commit (técnicamente es el archivo `.git/index`)
- **Git Directory (.git)**: El repositorio en sí, contiene toda la historia y metadatos del proyecto

## Comandos Fundamentales

### `git init`

Inicializa un nuevo repositorio Git en el directorio actual.

```bash
git init
```

Esto crea un subdirectorio `.git` que contiene todos los archivos necesarios del repositorio.

**¿Qué crea realmente?**

- `.git/objects/`: Almacena todo el contenido de tu base de datos
- `.git/refs/`: Almacena apuntadores a commits (branches, tags)
- `.git/HEAD`: Apunta a la branch actual
- `.git/config`: Configuración específica del proyecto

### `git status`

Muestra el estado del working directory y staging area.

```bash
git status
```

Te permite ver:

- Qué archivos han sido modificados
- Qué cambios están staged para el próximo commit
- Qué archivos no están siendo rastreados

**Variantes útiles:**

```bash
git status -s          # Formato corto
git status --branch    # Incluye información de la branch
```

### `git add`

Añade cambios del working directory al staging area.

```bash
# Añadir un archivo específico
git add archivo.txt

# Añadir todos los archivos modificados
git add .

# Añadir todos los archivos de un tipo
git add *.js

# Añadir de forma interactiva
git add -p
```

**Concepto importante**: `git add` no solo añade archivos nuevos, también "staged" las modificaciones de archivos ya rastreados.

### `git commit`

Guarda los cambios staged en el historial del repositorio.

```bash
# Commit con mensaje en línea
git commit -m "Mensaje descriptivo del cambio"

# Abrir editor para mensaje más detallado
git commit

# Commit saltando el staging (solo archivos ya rastreados)
git commit -a -m "Mensaje"

# Modificar el último commit
git commit --amend
```

**Anatomía de un commit:**

- **SHA-1 hash**: Identificador único de 40 caracteres
- **Autor**: Quién escribió el código
- **Committer**: Quién aplicó el commit
- **Fecha**: Timestamp del commit
- **Mensaje**: Descripción del cambio
- **Parent(s)**: Commit(s) anterior(es)
- **Tree**: Snapshot del estado del proyecto

## Otros Comandos Básicos Importantes

### `git log`

Muestra el historial de commits.

```bash
# Log básico
git log

# Log con estadísticas
git log --stat

# Log en una línea por commit
git log --oneline

# Log con gráfico de branches
git log --graph --oneline --all

# Log de los últimos N commits
git log -n 5
```

### `git diff`

Muestra diferencias entre commits, staging area y working directory.

```bash
# Diferencias no staged
git diff

# Diferencias staged
git diff --staged

# Diferencias entre dos commits
git diff commit1 commit2

# Diferencias en un archivo específico
git diff archivo.txt
```

### `git rm` y `git mv`

Eliminar y mover archivos de forma que Git lo rastree.

```bash
# Eliminar archivo
git rm archivo.txt

# Eliminar del staging pero mantener en disco
git rm --cached archivo.txt

# Mover/renombrar archivo
git mv viejo.txt nuevo.txt
```

## Configuración Inicial

Antes de empezar a trabajar, configura tu identidad:

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"

# Configurar editor por defecto
git config --global core.editor "code --wait"

# Ver toda la configuración
git config --list
```

## Ignorar Archivos: `.gitignore`

Archivos y patrones que Git debe ignorar:

```gitignore
# Archivos de compilación
*.o
*.exe

# Directorios
node_modules/
dist/

# Archivos del sistema
.DS_Store
Thumbs.db

# Archivos de configuración locales
.env
config.local.js
```

## Buenas Prácticas

1. **Commits atómicos**: Cada commit debe representar un cambio lógico único
2. **Mensajes descriptivos**: Explica el "qué" y el "por qué", no el "cómo"
3. **Formato del mensaje**:

   ```
   Título corto (50 caracteres o menos)

   Descripción más detallada si es necesario.
   Explica el contexto y la razón del cambio.
   ```

4. **Hacer commits frecuentemente**: No esperes a tener cambios masivos
5. **Revisar antes de commitear**: Usa `git diff --staged` antes de `git commit`

## Concepto Clave: El Grafo de Commits

Git almacena el historial como un **grafo acíclico dirigido (DAG)** de commits. Cada commit apunta a su padre, formando una cadena que representa la evolución del proyecto.

```
A <-- B <-- C <-- D (main)
```

Este modelo es fundamental para entender branches, merges y toda la potencia de Git.
