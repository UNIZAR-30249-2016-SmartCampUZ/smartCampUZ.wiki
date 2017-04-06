# Plan de lanzamientos
1. <a href="#roles">Roles de Scrum</a>
2. <a href="#hecho">Definiciones de hecho</a>
3. <a href="#pila">Creación de la pila del producto inicial y planificación de los lanzamientos</a>

# Roles de Scrum
<a name="roles" />

Tras la reunión de puesta en marcha del proyecto, los roles definitivos que se han decidido asumir son:
- **Dueño del producto:** Rubén Béjar
- **Scrum Master:** Sergio Martín
- **Equipo de desarrollo:** Catalin Dumitrache, Iñigo Gascón, Sergio Martín y Rubén Moreno

# Definición de hecho
<a name="hecho" />

- Todo el equipo de desarrollo pre-verifica los criterios de satisfacción (10 minutos).
- El producto ha sido incluido en la rama master del repositorio de la organización y supera todos los test unitarios y de integración automáticos con TravisCI, siguiendo un *[Integration-manager workflow](https://git-scm.com/book/it/v2/Distributed-Git-Distributed-Workflows)* (10 minutos).
- Tanto código de producto como su API están correctamente documentados siguiendo los estándares definidos en el documento de [estándares](https://github.com/UNIZAR-30249-2016-SmartCampUZ/smartCampUZ/wiki/Est%C3%A1ndares) (10 minutos).
- El código del producto sigue los estándares de codificación definidos en el documento de [estándares](https://github.com/UNIZAR-30249-2016-SmartCampUZ/smartCampUZ/wiki/Est%C3%A1ndares) (5 minutos).
- Los nombres de las variables, métodos y clases tienen que ser mínimamente descriptivos, así como guardar una consistencia semántica entre las distintas capas de implementación si se refieren al mismo concepto.

# Creación de la pila del producto inicial y planificación de los lanzamientos
<a name="pila" />

Tras realizar el refinamiento de las historias de usuario con el dueño de producto, la pila resultante con sus respectivos hitos y condiciones de satisfacción es:

## Lanzamiento 1
**Login (13)**
- Esta funcionalidad estará accesible siempre desde el navbar.
- El usuario podrá introducir un email de un usuario ya registrado y una contraseña para completar el login y poder acceder a la aplicación.
- El usuario no podrá autenticarse en el sistema con un email de un usuario no registrado.
- El sistema comprobará que la contraseña introducida coincide con la contraseña del usuario.
- El sistema redirigirá a la pantalla de administrador, a la de mantenimiento, o se quedará en la actual, dependiendo de si se ha autenticado como un usuario tipo administrador, mantenimiento, o profesor respectivamente.
- Esta funcionalidad estará disponible como un *modal* que se abre desde el botón iniciar sesión en el navbar.

**Dashboard (8)**
- El sistema siempre mostrará el mismo esqueleto en la pantalla de usuario independientemente de si ha iniciado sesión o no.
- El sistema siempre mostrará un mapa con el cual se puede interactuar para ayudar a las tareas de localización/filtrado en la mitad izquierda de la pantalla.
- El sistema siempre mostrará una lista de acciones asociada al tipo de usuario que se encuentre utilizándolo en la mitad derecha de la pantalla.
- El sistema siempre mostrará un navbar con el logo y al menos, la funcionalidad de inicio de sesión en la parte superior de la pantalla.

**Indicar feedback (8)**
- El usuario anónimo y el usuario profesor podrán reportar *feedback*.
- El usuario podrá seleccionar una localización en el mapa, en la sección de la izquierda de la pantalla, para marcar la zona en la que quiere reportar *feedback*.
- El sistema mostrará siempre la localización que se tiene seleccionada del mapa para reportar *feedback*.
- El usuario no podrá reportar *feedback* sin haber seleccionado previamente una localización en el mapa.
- El usuario tendrá visible permanentemente una opción en la sección de la derecha de la pantalla que muestre un formulario para reportar *feedback*.
- El formulario constará de una descripción de texto que no puede ser nulo y un botón para enviar la información al sistema.
- El sistema mostrará un mensaje indicando si se ha realizado o no la petición y un breve texto explicativo.

**Listar y filtrar todos los feedback (8)**
- El usuario administrador podrá listar y filtrar todos los *feedbacks*.
- El usuario administrador tendrá visible permanentemente una opción en la sección de la derecha de la pantalla que permitirá mostrar el listado de todos los *feedback*.
- El sistema mostrará inicialmente toda la lista de *feedbacks* sin aplicarle ningún filtro.
- El usuario administrador podrá seleccionar una localización en el mapa, en la sección de la izquierda de la pantalla, para filtrar la lista de *feedbacks* por localización.
- El usuario administrador podrá filtrar el listado con unas opciones, en la sección de la derecha de la pantalla, por el estado de los *feedback*.
- El sistema mostrará siempre la localización que se tiene seleccionada del mapa para filtrar *feedback*.

**Gestionar estado de feedback (5)**
- El usuario administrador dispondrá de un listado con todos los posibles estados de cada *feedback* que aparecerán en la parte derecha de la pantalla, una vez que pulse un determinado *feedback*.
- El usuario administrador podrá asignar un estado a un *feedback* desde el menú que aparezca cuando pulse sobre un *feedback* existente.
- El sistema contendrá los siguientes estados disponibles para los *feedbacks*: Asignado, Aprobado, Hecho, Confirmado, Denegado, Notificado.
- El sistema dispondrá de una política interna que regulará las transiciones de un estado a otro, permitiendo únicamente las transiciones válidas. 
- El usuario administrador podrá cambiar el estado de un *feedback*, desde el menú que aparece cuando pulse sobre un *feedback* de la lista de la derecha de la pantalla. 

**Asignar trabajador a un feedback (5)**
- El usuario administrador podrá asignar un trabajador existente en el sistema a un *feedback* cuando el estado del mismo es Asignado. Esto se hará desde la parte derecha de la pantalla, una vez que se pulse sobre un *feedback*.
- El sistema permitirá asignar un trabajador existente en el sistema a un *feedback* desde el menú que aparece una vez que pulse sobre un feedback en la parte derecha de la pantalla.

**Listar incidencias asignadas a worker (S)**
- El sistema permitirá listar las incidencias que tiene asignadas un trabajador. Se mostrará un listado permanente en la parte derecha de la pantalla del trabajador.
- Cada incidencia listada contendrá la localización, descripción y título.

**Indicar tarea hecha/problema (S)**
- El usuario trabajador podrá marcar una tarea como Hecha o como Problema.
- El sistema le asignará un estado de Hecho o de Problema a la tarea y desparecerá de la lista del worker.

**Listar huecos de un día**
- El back-end devolverá un listado de 24 horas indicando cuales están reservadas y cuales no.

**Solicitar reserva de aula (L)**
- El front-end enviará un listado de 24 horas indicando cuales se quieren reservar, ademas de localización, correo, descripción y día.

**Mandar correo de confirmación (S)**
- El sistema enviará un correo al usuario que haya solicitado una reserva para informarle de que se ha aprobado o denegado dicha reserva.

**Aprobar/denegar reserva de aula (M)**
- El usuario administrador podrá aprobar o denegar una reserva.
- En caso de aprobar una reserva, el sistema denegará todas aquellas que coincidan en día, hora y localización, indicando front-end de que éstas se han borrado para que actualice la lista y se le informe al administrador.

**Teselar el servicio de mapas WMS (M)**

**Ver reservas pendientes**
- El usuario administrador contará con un listado de reservas pendientes.
- Cada reserva mostrará la localización, correo del solicitante, descripción, día, listado de horas y tipo de usuario (no registrado o profesor).


## Lanzamiento 2
**Listar los feedback de una localización**  
**Solicitar cancelación de reserva de aula**  
**Cancelación de reserva de aula**