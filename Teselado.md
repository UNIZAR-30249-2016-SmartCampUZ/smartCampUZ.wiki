# Teselado del mapa con Geoserver:

**Para configurar Geoserver con el teselado:**

- Lanzar geoserver en vuestro equipo (cd a $GEOSERVER_HOME y ./bin/geoserver)
- Ir a localhost:8080/geoserver
- Iniciar sesión con user: admin y password: geoserver
- En el menú de la izquierda de geoserver ir al apartado Tile caching y pulsad sobre TileLayers.
- A continuación, si tenéis alguna TileLayer en lo que os salga, tenéis que borrlas todas (seleccionar todas y pulsar Remove selected cached layers en la parte superior). 
- Debéis agregar todas las layers una por una (Add a new cached layer -> y PULSÁIS SOBRE EL LINK DE LA COLUMNA NAME).
- Váis al tab Tile Caching
- Marcáis Create a cached layer for this layer
- En el apartado Style tenéis que poner el estilo de SmartCampuz desde el desplegable y guardáis la capa.
- Una vez tenéis todas, volvéis al apartado Tile Caching del menú de la izquierda de Geoserver y para cada capa tenéis que pulsar el link de la derecha que pone "seed/truncate". 
- En la nueva página que se os abre, pulsad el botón Submit DE ABAJO DEL TODO.
- Una vez hagáis lo anterior para todas las capas, habréis terminado. 
