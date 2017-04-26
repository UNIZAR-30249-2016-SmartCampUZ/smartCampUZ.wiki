# Teselado del mapa con Geoserver:

- Lanzar geoserver (cd a $GEOSERVER_HOME y ./bin/geoserver)
- Ir a localhost:8080/geoserver
- Iniciar sesión con user: admin y password: geoserver
- En el menú de la izquierda de geoserver ir al apartado Tile caching y pulsar sobre TileLayers.
- A continuación, si aparece alguna TileLayer, se deben borrar todas (seleccionar todas y pulsar Remove selected cached layers en la parte superior). 
- Se deben agregar todas las layers una por una (Add a new cached layer -> y PULSAR SOBRE EL LINK DE LA COLUMNA NAME).
- Ir al tab Tile Caching
- Marcar Create a cached layer for this layer
- En el apartado Style poner el estilo de SmartCampuz desde el desplegable y guardar la capa.
- Una vez se tengan todas, volver al apartado Tile Caching del menú de la izquierda de Geoserver y para cada capa se ha de pulsar el link de la derecha que pone "seed/truncate". 
- En la nueva página que se abre, pulsar el botón Submit DE ABAJO DEL TODO.
- Una vez se haga lo anterior para todas las capas, el proceso está terminado. 
