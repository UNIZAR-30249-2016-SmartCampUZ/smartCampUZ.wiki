# Manual de usuario

***Tus primeros pasos en la aplicación***

Smart Campuz es una página web dedicada a facilitar la vida de los estudiantes, profesores, gestores e incluso personal de mantenimiento del campus Rio Ebro de la Universidad de Zaragoza.

Pensada para ofrecer comodidades en tareas cotidianas del día a día, Smart Campuz provee funcionalidades como reservar aulas o indicar incidencias en cualquiera de las estancias del campus, además de permitir a los administradores del mismo asignar personas de mantenimiento a las incidencias, o aprobar o denegar una reserva de aula. 

Todo lo anterior está respaldado por una de las funcionalidades más llamativas del portal web: El mapa del campus del Rio Ebro, creado a partir de los datos de los planos oficiales, representado gráficamente coloreado por tipos de estancias y además navegable a través de las plantas de cada edificio.

#### Indicar una incidencia

Para indicar una incidencia en el campus, se debe acceder a la vista principal de la página y en el mapa se debe hacer click sobre la estancia en la que el usuario quiera dejar la incidencia (primero se debe elegir la planta correspondiente del eficio a través de los botones superiores al mapa). A continuación el sistema mostrará un formulario en la parte derecha de la pantalla. El usuario debe seleccionar la opción *Dejar sugerencia*, situada justo debajo del nombre de la localización seleccionada. Se debe introducir la descripción indicando la incidencia en cuestión y pulsar el botón *Enviar* para enviar la incidencia.
 
#### Reservar una estancia
 
Para reservar una estancia (laboratorio, aula, sala, etc), lo primero que se debe hacer es acceder a la vista principal de la página y hacer click en el mapa sobre la estancia que se quiera reservar. En caso de no estar seleccionada *Reservar zona* en la parte derecha de la pantalla, se debe seleccionar esta opción tras lo cual aparecerá un formulario intuitivo para elegir la fecha y la(s) hora(s) en las que se quiera reservar. Lo siguiente que se debe proveer es un correo electrónico de contacto, al que se indicará si la reserva ha sido aprobada o denegada. Además, es necesario introducir una descripción para indicar el uso que va a hacer de dicha estancia. Una vez estén completados todos los campos, se pulsará *Hacer reserva* y el sistema automáticamente pasará dicha reserva a una lista de reservas pendientes de aprobación. 

#### Aprobar o denegar una reserva

Esta funcionalidad únicamente afecta al usuario administrador y por lo tanto lo primero que se debe hacer es iniciar sesión con las credenciales del administrador. Para ello, se debe acceder a la página principal y pulsar *Iniciar sesión* (esquina superior derecha) y rellenar los campos *Correo electrónico* y *Contraseña* con dichas credenciales. Tras pulsar el botón *Iniciar sesión* en el formulario flotante, el sistema mostrará la interfaz del administrador. Desde la parte derecha de la pantalla, el usuario administrador deberá pulsar la pestaña *Reservas* tras lo cual se le mostrará un listado con todas las reservas pendientes de aprobar. Pinchando en una de ellas, no sólo podrá ver su información en detalle sino que también podrá aprobar o denegar dicha reserva, tras lo cuál le desaparecerá del listado. 

#### Cambiar el estado de una incidencia

Esta funcionalidad, al igual que la anterior, únicamente afecta al usuario administrador y por lo tanto lo primero que se debe hacer es iniciar sesión con las credenciales del administrador, tal como se ha indicado en el apartado anterior. Cuando al administrador logre iniciar sesión con sus credenciales, en la parte derecha de la pantalla se le mostrará un listado con todas las incidencias pendientes de resolver que los usuarios han enviado. El administrador podrá pulsar sobre cada una de ellas tras lo cual el sistema desplegará un menú con la información de la incidencia y los estados por los que esta puede pasar. El administrador entonces podrá modificar el estado de esa incidencia pulsando sobre el nuevo estado a asignar. Internamente, la política de estados se encargará de únicamente permitirle aquellas transiciones válidas. Por ejemplo, no podrá indicar el estado de una incidencia como *Hecha* si el estado inmediatamente anterior de la misma ha sido *Pendiente*, puesto que debería haber sido primero *Aprobada*.

#### Asignar un trabajador de mantenimiento a una tarea

Esta funcionalidad es una extensión de la anterior, puesto que se trata de cambiar el estado de una incidencia a uno *Asignado*. Cuando, desde la interfaz de administrador se pulse sobre el estado *Asignado* satisfactoriamente, el desplegable inferior ("Selecciona el trabajador") pasará de ser traslúcido a tener un color sólido y por tanto ser clickable. El administrador podrá seleccionar un worker clickando en este desplegable, tras lo cuál, a dicho worker le llegará una notificación de que se le ha sido asignada una incidencia.

#### Indicar una incidencia asignada a un trabajador como hecha o problemática

Esta funcionalidad únicamente afecta a los usuarios trabajadores y por lo tanto lo primero que se debe hacer es iniciar sesión con las credenciales del trabajador en cuestión. Una vez realizado el inicio de sesión, se mostrará una interfaz donde, en la parte derecha de la pantalla aparecerá el listado con las tareas o incidencias que tiene asignadas. Pulsando sobre cada una de ellas, el trabajador podrá ver los detalles de la tarea en cuestión (Localización y descripción) y podrá indicar que dicha tarea ha sido completada con éxito (pulsando el botón *Hecha*) o indicar que ha habido un problem (pulsando el botón *Problema*).