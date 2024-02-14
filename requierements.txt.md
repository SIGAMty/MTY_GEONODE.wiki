Este archivo es el que contiene las bases sobre las que se construirán los contenedores.

Es decir, son las dependencias del proyecto. Como base se tienen tres: 

* geonode-mapstore-client
* geonode-importer
* geonode

```

 -e git+https://github.com/GeoNode/geonode-mapstore-client.git@master#egg=django_geonode_mapstore_client
 -e git+https://github.com/GeoNode/geonode-importer.git@master#egg=geonode-importer
 -e git+https://github.com/GeoNode/geonode.git@master#egg=GeoNode

```

Es posible utilizar otras bases e incluso especificar una rama, por ejemplo: 

```

 -e git+https://github.com/gobiernodigitalmonterrey/geonode-mapstore-client.git@master#egg=django_geonode_mapstore_client
 -e git+https://github.com/gobiernodigitalmonterrey/geonode-importer.git@master#egg=geonode-importer
 -e git+https://github.com/gobiernodigitalmonterrey/geonode.git@master#egg=GeoNode

```