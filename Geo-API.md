# Geo API
1. <a href="#getmap">Get Map (WMS)</a>

# 1. Get Map (WMS)
<a name="getmap" />

GET /geoserver/gwc/service/wms

**URL parameters:**

service=WMS   
request=GetMap   
layers=Smart_CampUZ:**[mapID]**   
styles=[null]
format=image/png   
transparent=true   
version=1.1.0   
continuousWorld=false   
height=256   
width=256   
srs=EPSG:3857   
bbox=**[bounding box coordinates]**

**Response:**

Status 200: |  
----------- |
XML-WMS file | 