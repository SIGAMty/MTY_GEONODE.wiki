
Un projecto de Geonode es un envoltorio para crear contenedores de Docker personalizados.

La idea de este projecto es evitar crear forks de la plataforma de Geonode y agregar todas las modificaciones encima de esta base.

## Estructura del proyecto

Primero debemos entender la estructura del proyecto.
El proyecto se compone de los siguientes directorios:

```

MTY_GEONODE
|
|--- src: Contiene el código fuente del proyecto
|    |
|    |--- fixtures: Contiene los archivos de configuración de la base de datos
|    |
|    |--- homecollections:  Es una aplicación de Django que permite a los usuarios crear colecciones de etiquetas
|    |
|    |--- mty_geonode: Es la aplicación principal del proyecto y contiene las modificaciones por agregar
|    |    |
|    |    |--- templates: Estas son las plantillas para hacer override de las plantillas de Geonode
|    |    |
|    |    |--- static
|    |    |
|    |    |--- apps.py: Archivo de configuración de la aplicación que nos permite agregar configuraciones personalizadas una vez que la aplicación se ha cargado y ha sido configurada
|    |    |
|    |    |--- urls.py: Permite agregar rutas personalizadas a la aplicación
|    |    |
|    |    |--- settings.py : Permite agregar configuraciones personalizadas a la aplicación
|    |  
|    |--- requirements.txt: Archivo que contiene las dependencias del proyecto, es posible agregar dependencias personalizadas o forks del proyecto.
|
|--- docker: Contiene los archivos de configuración de los contenedores de Docker
|    |
|    |--- geoserver
|    | 
|    |--- geoserver_data
|    |
|    |--- letsencrypt
|    |
|    |--- nginx
|    |
|    |--- postgres

```






