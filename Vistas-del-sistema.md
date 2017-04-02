# Arquitectura del sistema y aspectos interesantes sobre la implementación y el despliegue
1. <a href="#1">Modelo de datos - Vista de módulos</a>
1. <a href="#2">Visión general del sistema - Vista de CyC</a>
1. <a href="#3">Despliegue - Vista de distribución</a>

<a name="1" />

## 1.1 Modelo de datos - Vista de módulos

En este vista se puede apreciar los elementos del modelo de datos así como sus relaciones entre sí. El diseó s eha hecho bajo la técnica de *Domain Driven Design* cumpliendo sus pautas y principios. Por ello los únicos elementos que aparecen en él son Entidades, Objetos Valor, Servicios y Repositorios. De manera inherente encontramos también los agregados de Worker y Report. En este momento aun no se ha considerado necesaria la inclusión de ningun objeto factoría.

Las únicas decisiones de peso que cabría destacar con la relación entre la entidad Worker y la entidad Report ya que existían tres soluciones posibles:

La primera de ellas era prescindir totalmente de su relación y referenciar al Worker desde el Report mediante su id. Se desechó esa opción ya que no era la más conveniente.

La segunda opción era una relación bidireccional que permitiera la navegabilidad desde ambos puntos. Si bien era interesante dicha posibilidad, no era necesaría en este momento así que tampoco se optó por esta.

Finalmente la tercera opción y la que fue escogida por equipo fue dotar de navegabilidad desde el Report al Worker ya que era una relación más intuitiva y que iba a ser necesaría en un futuro temprano.

[[images/diagrams/Modelo.png]]

<a name="2" />

## 1.2 Visión general del sistema - Vista de CyC

Este vista es especialmente interesante debido a que muestra la clara organización en 3 capas siguiendo el principio de arquitectura exagonal. Gracias al principio de inversión de dependencias los objetos del modelo no actuan directamente con las implementaciones de la capa de infraestructura, la cual no están autorizados a usar.

También es interesante el papel que juega GeoServer, que ofrece una API propia que es usada automáticamente por el frontend para visualizar los mapas de forma transparente para el usuario.

[[images/diagrams/Bajo nivel - Diagrama CyC.png]]

<a name="3" />

## 1.3 Despliegue - Vista de distribución

En este vista se puede apreciar el despliegue de la aplicación siendo Spring el contenedor de la misma y con GeoServer como servicio auxiliar. La base de datos en PostgreSQL almacena tanto los mapas como la información necesaria para le funcionamiento de la aplicación y el modelo.

[[images/diagrams/Despliegue.png]]