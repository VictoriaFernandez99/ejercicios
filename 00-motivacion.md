# Motivación: ¿Por qué Git?

## ¿Qué Problema Resuelve Git?

## Breve Historia de los Sistemas de Control de Versiones

Los sistemas de control de versiones han evolucionado a través de varias generaciones:

### Primera Generación: Sistemas Locales (1972-1982)

**SCCS (Source Code Control System, 1972)** y **RCS (Revision Control System, 1982)** fueron los primeros sistemas. Trabajaban con archivos individuales en una máquina local, sin capacidad de colaboración.

```
Limitaciones:
- Un archivo a la vez
- Sin soporte para red
- Sin colaboración real
```

### Segunda Generación: Sistemas Centralizados (1986-2000)

**CVS (Concurrent Versions System, 1986)** y **SVN (Subversion, 2000)** introdujeron el modelo cliente-servidor:

```
       Servidor Central
           /  |  \
          /   |   \
     Dev A  Dev B  Dev C
```

**Características:**

- Repositorio central único
- Operaciones requieren conexión al servidor
- Branches costosas y lentas
- Si el servidor falla, nadie puede colaborar

### Tercera Generación: Sistemas Distribuidos (2000-presente)

Los sistemas distribuidos comenzaron antes de 2005, con **BitKeeper (2000)** como uno de los primeros ejemplos comerciales. Sin embargo, **Git (2005)**, **Mercurial (2005)**, y **Bazaar (2005)** popularizaron y democratizaron el control de versiones distribuido. Git fue creado como una alternativa open source a BitKeeper, optimizando rendimiento y diseño.

```
Servidor (Gitea/GitHub/GitLab)
    ├── Dev A (repositorio completo)
    ├── Dev B (repositorio completo)
    └── Dev C (repositorio completo)
```

### El Nacimiento de Git

Git fue creado por **Linus Torvalds** en 2005 por necesidad:

**El contexto:**

- El kernel de Linux usaba BitKeeper (propietario)
- BitKeeper revocó el acceso gratuito
- Linus necesitaba un sistema que no existía

**Objetivos de diseño de Git:**

1. Velocidad extrema
2. Diseño simple
3. Soporte robusto para desarrollo no-lineal (miles de branches paralelas)
4. Completamente distribuido
5. Capaz de manejar proyectos masivos (como el kernel de Linux)

## Actividad: Colaboración Sin Control de Versiones

Entren a <http://charla.git.pagnus.net:8080/files/>.

## Git: El Estándar de la Industria

Hoy en día, Git es el **estándar de facto** en la industria del software. Prácticamente todas las empresas tecnológicas, desde startups hasta gigantes como Google, Microsoft y Meta, utilizan Git como su sistema de control de versiones. Plataformas como GitHub, GitLab y Bitbucket han construido ecosistemas completos alrededor de Git, convirtiéndolo en una habilidad esencial para cualquier desarrollador.

## Más Allá del Código

Git no solo sirve para código de programación. Se usa para:

- **Documentación**: Este mismo material está en Git
- **Configuración**: Infraestructura como código
- **Libros**: Escritores usan Git para versionar sus manuscritos
- **Diseño**: Archivos de configuración de herramientas de diseño
- **Legal**: Versionado de contratos y documentos legales
- **Ciencia**: Papers y datos de investigación
