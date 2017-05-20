# Arquitectura del sistema y aspectos interesantes sobre la implementación y el despliegue

El diseño de la aplicación se ha realizado siguiendo el patrón Cliente/Servidor con una interfaz HTTP orientada a procedimientos. Las tecnologías que se han decidido implementar son: *Spring Framework* como contenedor de la aplicación web por todas sus facilidades y posibilidades de extensión. *JUnit4* como framework de testing. *Gradle* para automatizar la construcción de la aplicación. *AngularJS* como framework de forntend. *Hibernate* como framework de persistencia que encapsula el acceso a la base de datos *PostgreSQL*, escogida por su soporte para datos y búsquedas espaciales. *GeoServer* como servidor de imágenes georeferenciadas. *TravisCI* como herramienta de testing automática junto con *Codecov*, ambas usadas en entornos de integración continua.

1. <a href="#1">Modelo de clases - Vista de módulos</a>
1. <a href="#2">Visión general del sistema - Vista de CyC</a>
1. <a href="#3">Paquetes - Vista de módulos</a>
1. <a href="#4">Despliegue - Vista de distribución</a>

<a name="1" />

## 1.1 Modelo de clases - Vista de módulos

### Descripción de la vista
En esta vista se pueden apreciar los elementos del modelo de clases así como sus relaciones entre sí. El diseño se ha hecho bajo la técnica de *Domain Driven Design* cumpliendo sus pautas y principios. Por ello, los únicos elementos que aparecen en él son Entidades, Objetos Valor, Servicios y Repositorios. De manera explícita encontramos también los agregados de Worker, Report y Respository. Cabe destacar que las implementaciones de las Interfaces se encuentran en la capa de infraestructura como se verá en el apartado <a href="#3">Paquetes - Vista de módulos</a>. En este momento aun no se ha considerado necesaria la inclusión de ningún objeto factoría.

### Exposición de Razones
Las únicas decisiones de peso que cabría destacar son con la relación entre la entidad Worker y la entidad Report ya que existían tres soluciones posibles:

- La primera de ellas era prescindir totalmente de su relación y referenciar al Worker desde el Report mediante su id. Se desechó esa opción ya que no era la más conveniente.

- La segunda opción era una relación bidireccional que permitiera la navegabilidad desde ambos puntos. Si bien era interesante dicha posibilidad, no era necesaria en este momento así que tampoco se optó por esta.

- Finalmente la tercera opción y la que fue escogida por equipo fue dotar de navegabilidad desde el Report al Worker ya que era una relación más intuitiva y que iba a ser necesaria en un futuro temprano.

Por otro lado se ha decidido introducir el VO TimeReservation en lugar de recurrir directamente a un array por tres motivos claros motivos:

- El primero de ellos es que encapsulándolo en un VO dotamos de mayor sentido a los datos y ganamos legibilidad.

- El segundo motivo es que así ganamos en funcionalidad ya que tenemos una clase donde implementar la operación de clausura *.isCompatibleWith()*

- El tercero es que de esta forma ganamos abstracción en su implementación de modo que se puede codificar el array como una máscara de bits de manera transparente al resto de clases.

### Diagrama
[[images/diagrams/Modelo.png]]

<a name="2" />

## 1.2 Visión general del sistema - Vista de CyC

### Descripción de la vista
Esta vista es especialmente interesante debido a que muestra la clara organización en 3 capas siguiendo el principio de arquitectura hexagonal. Gracias al principio de inversión de dependencias, los objetos del modelo no actúan directamente con las implementaciones de la capa de infraestructura, la cual no están autorizados a usar.

También es interesante el papel que juega GeoServer, que ofrece una API propia que es usada automáticamente por el front-end para visualizar los mapas de forma transparente para el usuario.

### Interfaces
- [Geo API](https://github.com/UNIZAR-30249-2016-SmartCampUZ/smartCampUZ/wiki/Geo-API)
- [RESTful API](https://github.com/UNIZAR-30249-2016-SmartCampUZ/smartCampUZ/wiki/API-web)
- [App Interface (*application* package)](https://unizar-30249-2016-smartcampuz.github.io/)
- [Model Interface (*model* package)](https://unizar-30249-2016-smartcampuz.github.io/)


### Exposición de Razones
Las decisiones han sido escasas ya que la arquitectura hexagonal dicta claramente las responsabilidades de los elementos dada su naturaleza. La única decisión que se afrontó en este aspecto fue entre la externalización de la persistencia en dos sistemas de bases de datos diferentes, uno para GeoServer y otro para el servicio web, o su implementación en una misma. Finalmente se optó por la segunda opción debido a su sencillez de implementación. No obstante una posible mejora sería utilizar los SGDBs específicos más adecuados por su rendimiento en función de las necesidades.

Ambos diagramas representan el mismo nivel de abstracción en componentes pero de diferencian en el detalle de sus conectores.

### Diagrama de alto nivel
[[images/diagrams/Bajo nivel - Diagrama CyC.png]]

### Diagrama de bajo nivel
[[images/diagrams/Bajo nivel - Diagrama CyCv2.png]]

<a name="3" />

## 1.3 Paquetes - Vista de módulos

### Descripción de la vista
En esta vista se aprecia la organización en paquetes de la aplicación completa respetando las tres capas de la arquitectura exagonal desde el enfoque del código estático. El detalle de los módulos pertenecientes a la capa del Modelo se ha expuesto previamente en el apartado <a href="#1">Modelo de datos - Vista de módulos</a>.

### Exposición de Razones
Poco cabe destacar en este apartado. Las relaciones de uso se han respetado adecuadamente de modo que las capas inferiores no están autorizadas a usar código de capas superiores habiéndose recurriendo a la inversión de dependencias para no incumplir este aspecto.

### Diagrama
[[images/diagrams/Paquetes.png]]

<a name="4" />

## 1.4 Despliegue - Vista de distribución

### Descripción de la vista
En esta vista se puede apreciar el despliegue de la aplicación siendo Spring el contenedor de la misma y con GeoServer como servicio externo. La base de datos en PostgreSQL almacena tanto los mapas como la información necesaria para el funcionamiento de la aplicación y el modelo.

### Exposición de Razones
Como se ha comentado en el punto anterior, la principal decisión es con respecto a los sistemas de persistencia decidiendo implementar en una primera fase un servidor *single node* no escalable pero dejando abierta la posibilidad de reemplazar el sistema de almacenamiento de una forma sencilla.

### Diagrama
[[images/diagrams/Despliegue.png]]