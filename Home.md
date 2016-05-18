Social Heart se desarrolló en el sistema operativo Ubuntu 15.10 usando el editor de texto Sublime Text.

Se probó de manera local en los sistemas operativos:
* **Ubuntu**: 15.10
* **Windows**: 8.1

Pruebas en servidores:
* **Heroku**
* **Ubuntu Server**: 14.04.4 LTS

## Deploy
[Procedimiento para hacer deploy al servidor de ESPOL](https://github.com/gartec/socialheart-datamining/wiki/Deploy)

## Requerimientos
Para correr la aplicación de manera local o en un servidor, inicialmente se necesita tener instalado los siguiente:
* **Ruby**: 2.2.1
* **Rails**: 4.2.4
* **Postgres**

## Instalación
### Instalación de proyecto y gemas
1. Descargar el proyecto o clonarlo directamente a su ordenador.
2. Por la terminal acceder al directorio de socialheart y ejecutar el comando `bundle install` para instalar las gemas.

[Gemas adicionales](https://github.com/gartec/socialheart-datamining/wiki/Gemas-adicionales) que se utilizaron en el proyecto.

Lista completa de gemas utilizadas: [Gemfile](https://github.com/gartec/socialheart-datamining/blob/master/Gemfile)

## Base de datos
[Gráfico de la Base de datos](https://github.com/gartec/socialheart-datamining/wiki/Base-de-datos-(MER))

## Omniauth
Para cambiar los identificadores y claves de las aplicaciones, editar [config/initializers/omniauth.rb](https://github.com/gartec/socialheart-datamining/blob/master/config/initializers/omniauth.rb).

## Procesos
* [Autenticación](https://github.com/gartec/socialheart-datamining/wiki/Diagramas-de-procesos#proceso-de-autenticaci%C3%B3n)
* [Obtención de datos](https://github.com/gartec/socialheart-datamining/wiki/Diagramas-de-procesos#proceso-de-obtenci%C3%B3n-de-datos)