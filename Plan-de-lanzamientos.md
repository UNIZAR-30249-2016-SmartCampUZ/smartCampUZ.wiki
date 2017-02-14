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
#Definiciones de hecho
- Todo el equipo de desarrollo pre-verifica los criterios de satisfacción (10 minutos).
- El producto ha sido incluido en la rama master del repositorio de la organización y supera todos los test de integración y automáticos con TravisCI, siguiendo un *[Integration-manager workflow](https://git-scm.com/book/it/v2/Distributed-Git-Distributed-Workflows)* (10 minutos).
- Tanto código de producto como su API están correctamente documentados siguiendo los estándares definidos en el documento de [estándares](https://github.com/UNIZAR-30249-2016-SmartCampUZ/smartCampUZ/wiki/Est%C3%A1ndares) (10 minutos).
- El código del producto sigue los estándares de codificación definidos en el documento de [estándares](https://github.com/UNIZAR-30249-2016-SmartCampUZ/smartCampUZ/wiki/Est%C3%A1ndares) (5 minutos).
- Los nombres de las variables, métodos y clases tienen que ser mínimamente descriptivos, así como guardar una consistencia semántica entre las distintas capas de implementación si se refieren al mismo concepto.

<a name="pila" />
#Creación de la pila del producto inicial y planificación del lanzamiento
Tras realizar el refinamiento de las historias de usuario con el dueño de producto, la pila resultante con sus respectivos hitos y condiciones de satisfacción es:

##Lanzamiento 1

Registro (2):
- El usuario podrá llegar a esta funcionalidad desde la pantalla de login y pulsando el botón de registro.
- El usuario podrá introducir un nombre de usuario, una contraseña (dos veces) y una dirección de correo para completar el registro y poder acceder a la aplicación.
- El usuario podrá decidir si quiere registrarse con rol de administrador o con rol de trabajador.
- El usuario no podrá introducir un nombre de usuario, una contraseña y una dirección de correo con una longitud mayor a 50 caracteres en cada una de ellas.
- El sistema comprobará que las contraseñas introducidas coinciden, y que la dirección de correo es válida.
- El usuario no podrá registrarse con un nombre ya registrado, o con un nombre en blanco.
- El sistema redirigirá a la pantalla de home.
- Esta funcionalidad estará disponible en la pantalla de registro.

Inicio de sesión (3):
- Esta funcionalidad será la primera que un nuevo usuario verá.
- El usuario podrá introducir un nombre de usuario ya registrado y una contraseña para completar el login y poder acceder a la aplicación.
- El usuario no podrá entrar a la aplicación con un nombre de usuario no registrado.
- El sistema comprobará que la contraseña introducida coincide con la contraseña del usuario.
- El sistema redirigirá a la pantalla de home.
- Esta funcionalidad estará disponible en la pantalla de login.