Este archivo es el que contiene las bases sobre las que se construirán los contenedores.

Es decir, son las dependencias del proyecto. Como base se tienen tres: 

* geonode-mapstore-client
* geonode-importer
* geonode

```

 -e git+https://github.com/gobiernodigitalmonterrey/geonode-mapstore-client.git@master#egg=django_geonode_mapstore_client
 -e git+https://github.com/gobiernodigitalmonterrey/geonode-importer.git@master#egg=geonode-importer
 -e git+https://github.com/gobiernodigitalmonterrey/geonode.git@master#egg=GeoNode

```