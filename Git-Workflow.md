# Git Workflow de Nugget-UI

La siguiente wiki sirve para aclarar la forma de trabajar dentro del proyecto **Nugget-UI** y aquellas buenas prácticas que mantengan el repositorio saludable. 

Un **Git Workflow** es un conjunto de convenciones y buenas prácticas que definen la rutina correcta de colaboración en un proyecto de software bajo el sistema de control de versiones llamado "Git".

Como introducción se recomienda seguir la siguiente guía visual oficial de github llamada [Github Flow](https://guides.github.com/introduction/flow/).

Un Git Workflow se basa en los siguientes "elementos" de Git y específicamente para este proyecto también elementos de Github:

- Branchs
- Commits
- Pull Request (llamado también PR)
- Code Reviews
- Merges

Curiosamente el flujo se cumple exactamente en el mismo orden que son descritos los elementos arriba, por la tanto se describirán las prácticas recomendadas en dicho orden.

### 1. Branchs

Por convención se proponen las siguientes ramas en el proyecto:

1. Rama de **feature**.- Esta rama cambia en su nombre. Se genera cada que un nuevo issue va a ser trabajado. El miembro asignado debe crear una nueva rama con la convención "**feature-[issueNumber]-[name]**" donde *issueNumber* es el número de issue que se trabajará en dicha rama y *name* es un nombre breve que explica la rama.
2. Rama **development**.- Esta rama es el lugar donde todas las ramas de features se juntan y estabilizan. Se llega a esta rama a partir de un PR solicitando un merge de una rama de feature con la rama development.
3. Rama **release**.- Esta rama anuncia que en un determinado punto de la rama "development" se creará una nueva versión. Release recibe merge de development a través de un "PR de release".
4. Rama **master**.- Es la rama que contiene la versión más estable posible del proyecto, y se considera la rama de donde se hace el deploy a producción (es la rama pública). Recibe merge de release a través de un "PR productivo".

El orden en jerarquía queda como:

> feature < development < release < master

### 2. Commits

Una vez que se crea la rama de feature se trabaja en los diferentes cambios de código o implementaciones de nuevos features. Cada "Commit" realizado debe incluir las siguientes características:

1. Debe incluir en el título un tag al issue al que pertenece. Por ejemplo: El miembro **Carlitos** crea la rama **feature-46-boton-loco** y quiere realizar un commit a su rama, el nombra el commit de la siguiente manera:

> #46 Adicción del botón loco

2. Es muy preferible que se acompañe al commit de un comentario desglosando con mayor detalle los cambios añadidos dentro del commit. 
3. Por convención el título del commit siempre es obligatorio y siempre debe ser lo suficiente descriptivo como para sobreentender que cambios contiene.

### 3. Pull Requests

Los Pull Requests (abreviados PR) son solicitudes para mezclar (hacer merge) de los cambios de una rama de bajo nivel a una rama un nivel mayor inmediato (por ejemplo feature => development). Hay tres tipos de PR:

- **PR dev** (feature => development)
- **PR release** (development => release)
- **PR prod** (release => master)

Todos son idénticos en función, estructura y formato, solo cambia de que rama hacia que rama se hace el PR. Siempre que se crea un PR se debe asignar mínimo a 2 personas que realicen revisión de dicho PR.

### 4. Code Reviews

Cuando se abre un PR este debe pasar por un proceso de aprobación, es decir, para que se realize la acción de "merge" entre dos ramas a partir de un merge es requerido realizar una aprobación.

Dicha aprobación se llama "Code Review", el cuál los encargados de revisar el PR analizan los commits y el código dentro del PR, y validan que se cumplan los requisitos de los cambios. Cuando todas las personas asignadas aprueban el PR se hace merge con la rama seleccionada.

> NOTA IMPORTANTE: Siempre hay que verificar al momento de crear el PR cual es la rama seleccionada para hacer merge. Por defecto github selecciona master y esto puede ser un error si no es un PR productivo.

### 5. Merge

El proceso de merge es simple. Implica juntar 2 ramas a partir de un PR, no tiene mayor ciencia. Por convención solo se debería hacer merge de ramas a partir de un PR.

> NOTA: Siempre que un PR de development sufre merge todas las ramas de features relacionadas deben ser cerradas. Solo se cierran ramas de features, el resto se mantienen abiertas y formas parte del git workflow.