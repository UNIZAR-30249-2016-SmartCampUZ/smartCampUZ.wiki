#Plan de lanzamientos
1. <a href="#roles">Roles de Scrum</a>
2. <a href="#hecho">Definiciones de hecho</a>
3. <a href="#pila">Creación de la pila del producto inicial y planificación del lanzamiento</a>

<a name="roles" />
# Roles de Scrum
Tras la reunión de puesta en marcha del proyecto, los roles definitivos que se han decidido asumir son:
- **Dueño del producto:** Rubén Béjar
- **Scrum Master:** Sergio Martín
- **Equipo de desarrollo:** Catalin Dumitrache, Iñigo Gascón, Sergio Martín y Rubén Moreno

<a name="hecho" />
#Definición de hecho
- Todo el equipo de desarrollo pre-verifica los criterios de satisfacción (10 minutos).
- El producto ha sido incluido en la rama master del repositorio de la organización y supera todos los test de integración y automáticos con TravisCI, siguiendo un *[Integration-manager workflow](https://git-scm.com/book/it/v2/Distributed-Git-Distributed-Workflows)* (10 minutos).
- Tanto código de producto como su API están correctamente documentados siguiendo los estándares definidos en el documento de [estándares](https://github.com/UNIZAR-30249-2016-SmartCampUZ/smartCampUZ/wiki/Est%C3%A1ndares) (10 minutos).
- El código del producto sigue los estándares de codificación definidos en el documento de [estándares](https://github.com/UNIZAR-30249-2016-SmartCampUZ/smartCampUZ/wiki/Est%C3%A1ndares) (5 minutos).
- Los nombres de las variables, métodos y clases tienen que ser mínimamente descriptivos, así como guardar una consistencia semántica entre las distintas capas de implementación si se refieren al mismo concepto.

<a name="pila" />
#Creación de la pila del producto inicial y planificación del lanzamiento
Tras realizar el refinamiento de las historias de usuario con el dueño de producto, la pila resultante con sus respectivos hitos y condiciones de satisfacción es:

##Lanzamiento 1
**Login (13)**
- Esta funcionalidad estará accesible siempre desde el navbar.
- El usuario podrá introducir un nombre de usuario ya registrado y una contraseña para completar el login y poder acceder a la aplicación.
- El usuario no podrá autenticarse en el sistema con un nombre de usuario no registrado.
- El sistema comprobará que la contraseña introducida coincide con la contraseña del usuario.
- El sistema redirigirá a la pantalla de administrador, a la de mantenimiento, o se quedará en la actual, dependiendo de si se ha autenticado como un usuario tipo administrador, mantenimiento, o profesor respectivamente.
- Esta funcionalidad estará disponible como un *modal* que se abre desde el botón iniciar sesión en el navbar.

**Dashboard (8)**
- El sistema siempre mostrará el mismo esqueleto en la pantalla de usuario independientemente de si ha iniciado sesión o no.
- El sistema siempre mostrará un mapa con el cual se puede interactuar para ayudar a las tareas de localización/filtrado en la mitad izquierda de la pantalla.
- El sistema siempre mostrará una lista de acciones asociada al tipo de usuario que se encuentre utilizándolo en la mitad derecha de la pantalla.
- El sistema siempre mostrará un navbar con el logo y al menos, la funcionalidad de inicio de sesión en la parte superior de la pantalla.

**Indicar feedback (8)**
- El usuario anónimo y el usuario profesor podrán reportar feedback.
- El usuario podrá seleccionar una localización en el mapa, en la sección de la izquierda de la pantalla, para marcar la zona en la que quiere reportar feedback.
- El sistema mostrará siempre la localización que se tiene seleccionada del mapa para reportar feedback.
- El usuario no podrá reportar feedback sin haber seleccionado previamente una localización en el mapa.
- El usuario tendrá visible permanentemente una opción en la sección de la derecha de la pantalla que muestre un formulario para reportar feedback.
- El formulario constará de una descripción de texto que no puede ser nulo y un botón para enviar la información al sistema.
- El sistema mostrará un mensaje indicando si se ha realizado o no la petición y un breve texto explicativo.

**Listar y filtrar todos los feedback (8)**
- El usuario administrador podrá listar y filtrar todos los feedbacks.
- El usuario administrador tendrá visible permanentemente una opción en la sección de la derecha de la pantalla que permitirá mostrar el listado de todos los feedback.
- El sistema mostrará inicialmente toda la lista de feedbacks sin aplicarle ningún filtro.
- El usuario administrador podrá seleccionar una localización en el mapa, en la sección de la izquierda de la pantalla, para filtrar la lista de feedbacks por zona.
- El usuario administrador podrá filtrar el listado con unas opciones, en la sección de la derecha de la pantalla, por el estado de los feedback.
- El sistema mostrará siempre la localización que se tiene seleccionada del mapa para filtrar feedback.

**Gestionar estado de feedback (5)**
- 

**Asignar trabajador a un feedback (5)**
- 

**Listar incidencias asignadas a worker (S)**
- 

**Indicar tarea hecha/problema (S)**
- 
**Solicitar reserva de aula (L)**
- 
**Mandar correo de confirmación (S)**
- 
**Aprobar/denegar reserva de aula (M)**
- 
**Aplicar estilo cartográfico al servicio WMS (M)**
- 
**Teselar el servicio de mapas WMS (M)**
- 

##Lanzamiento 2
**Listar los feedback de una localización**
**Solicitar cancelación de reserva de aula**
**Cancelación de reserva de aula**