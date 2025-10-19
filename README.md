# Aprendiendo Git

Este repositorio contiene material teórico y algunos ejercicios prácticos para aprender Git.

## Contenido

#### 0. Motivación: ¿Por qué Git?

**[00-motivacion.md](00-motivacion.md)**

- Actividad práctica de colaboración sin control de versiones
- Problemas que Git resuelve
- Historia de los sistemas de control de versiones: de sistemas locales a distribuidos
- Git como la solución actual y estándar de la industria
- El poder del versionado e historia de cambios

---

#### 1. Fundamentos de Git

**[01-conceptos-basicos.md](01-conceptos-basicos.md)**

- Los tres estados de Git
- Comandos básicos: `init`, `add`, `commit`, `status`, `log`
- Configuración inicial y `.gitignore`
- El grafo de commits

**Ejercicios:**

- Crear un repositorio local
- Niveles introductorios de [Learn Git Branching](https://learngitbranching.js.org/)

---

#### 2. Trabajo con Branches

**[02-branches-merging.md](02-branches-merging.md)**

- Creación y navegación entre branches
- Fast-forward vs three-way merge
- Resolución de conflictos
- Estrategias de branching (Git Flow, GitHub Flow)

**Ejercicios:**

- Niveles de branches en [Learn Git Branching](https://learngitbranching.js.org/)
- Ejercicio práctico: Resolución de conflictos (ver branch `00-conflictos`)

---

#### 3. Colaboración con Repositorios Remotos

**[03-trabajo-remoto.md](03-trabajo-remoto.md)**

- `clone`, `fetch`, `pull`, `push`
- Configuración de remotos
- Workflows colaborativos
- Trabajar con forks

**Ejercicios:**

- Niveles de remotos en [Learn Git Branching](https://learngitbranching.js.org/)

---

#### 4. Técnicas Avanzadas

**[04-git-avanzado.md](04-git-avanzado.md)**

- `rebase` y rebase interactivo
- `cherry-pick` para commits selectivos
- `reset`, `reflog`, `stash`
- `bisect`, hooks, y más

**Ejercicios:**

- Ejercicio de `bisect`
- Niveles avanzados de [Learn Git Branching](https://learngitbranching.js.org/)

---

### Ejercicios Prácticos en Branches

Los ejercicios están en su propia **branch**. Para acceder a un ejercicio específico:

```bash
# Ver todas las branches disponibles
git branch -a

# Cambiar a un ejercicio específico
git checkout nombre-del-ejercicio
```

## Recursos Adicionales

- [Pro Git Book](https://git-scm.com/book/en/v2) - Libro oficial (gratis)
- [Learn Git Branching](https://learngitbranching.js.org/) - Tutorial interactivo
- [Oh Shit, Git!?!](https://ohshitgit.com/) - Soluciones a problemas comunes
