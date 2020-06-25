Framework de desarrollo de aplicaciones web en Java Spring Boot:
================================================================
La aplicación inicial es una aplicación para gestionar listas de tareas pendientes de los usuarios de la aplicación. Se pueden registrar y logear usuarios y los usuarios registrados pueden añadir, modificar y borrar tareas pendientes de hacer.

Flujo de trabajo
================
la aplicación se desarrolla de forma iterativa, utilizando inicialmente un flujo de trabajo Git denominado feature branch en el que cada característica nueva se implementa en una rama separada que después se mezcla con la rama principal de desarrollo. 

Para implementar este flujo de trabajo se utilizan los siguientes instrumentos de GitHub que facilitan la comunicación entre los miembros del equipo:
- Issues (incidencias): GitHub permite abrir issues (incidencias o tareas), asignarlos a personas, realizar comentarios, asignar etiquetas y cerrarlos cuando la implementación ha terminado.
Se definen distintos tipos de issues en función de su propósito: bug, technical, enhancement. Los issues que implementan una historia de usuario se etiquetan con el código de la historia de usuario.
- Cada issue se desarrolla en una rama de Git y se integrará en la rama master haciendo un pull request.
- Pull Requests: Un pull request permite avisar al equipo de que se va a integrar en la rama principal una rama con un desarrollo nuevo. Cuando se crea un PR, GitHub crea una página en la que se pueden realizar comentarios, revisiones de código o definir políticas de aceptación del PR.
Cada issue se implementa en una rama separada de git y se integran en la rama master haciendo un pull request. Cuando se mezcla el PR en master el issue se cerrará.

- Milestones y Releases: Cada issue se etiqueta con el milestone en el que queremos que se lance. Para identificar el milestone se usará el versionado semántico: MAJOR.MINOR.PATCH.

Se usará la funcionalidad de GitHub Releases para etiquetar los commits en los que se quiere marcar una versión nueva del proyecto. 

- Tablero de proyecto: Un tablero de proyecto nos ayudará a hacer un seguimiento de en qué estado se encuentra cada issue o PR: cuáles han sido implementados, cuáles faltan por asignar, implementar, probar, etc. Se utilizará la funcionalidad propia de GitHub llamada Projects.

También se utilizará un panel de Trello para representar las historias de usuario que se van implementando en el proyecto.

Importante
==========
Puede parecer redundante el uso de dos tableros, uno para las historias de usuario y otro para los issues y PR. La justificación es que los objetivos de ambos tableros son distintos (y los contenidos también). El tablero de GitHub será un tablero técnico gestionado por el equipo de desarrollo. En terminología de Scrum será el sprint backlog. Mientras que el tablero Trello es un tablero de funcionalidades de usuario, que es gestionado por el product owner, usado por el equipo de desarrollo y puede ser compartido también con clientes y gerencia. En la terminología de Scrum será el product backlog.




