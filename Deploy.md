## Stack utilizado en el servidor
* **Rails**: 4.2.4
* **Nginx**
* **Unicorn**
* **Postgresql**

## Deployment
* **Capistrano 3**

## Conexión al servidor (vía ssh, solo dentro de la red de Espol)

 `ssh diego@200.10.147.248`

 contraseña: `*******`

## Instalación de software y configuración de servicios
1. [Instalación de software y paquetes](https://github.com/gartec/socialheart-datamining/wiki/Instalaci%C3%B3n-de-software-y-paquetes) 
2. [Instalación de Ruby](https://github.com/gartec/socialheart-datamining/wiki/Instalaci%C3%B3n-de-Ruby)
3. [Configuración de Postgres](https://github.com/gartec/socialheart-datamining/wiki/Configuraci%C3%B3n-de-Postgres)
4. [Configuración de Nginx](https://github.com/gartec/socialheart-datamining/wiki/Configuraci%C3%B3n-de-Nginx)
5. [Configuración de Unicorn](https://github.com/gartec/socialheart-datamining/wiki/Configuraci%C3%B3n-de-Unicorn)

## Creación y edición de archivos de configuración para hacer deploy (desarrollo)
Escribiendo en la terminal dentro del directorio de socialheart, `bundle binstubs capistrano`, seguido de `cap install`, se crean los siguientes 3 primeros archivos:

1. [Capfile](https://github.com/gartec/socialheart-datamining/blob/master/Capfile)

2. [config/deploy.rb](https://github.com/gartec/socialheart-datamining/blob/master/config/deploy.rb)

3. [config/deploy/production.rb](https://github.com/gartec/socialheart-datamining/blob/master/config/deploy/production.rb)

4. [config/unicorn.rb](https://github.com/gartec/socialheart-datamining/blob/master/config/unicorn.rb)

Por último escribir en la terminal `rake secret`, esto no retornará una clave. La copiar la clave y conectarse al servidor por ssh.

Una vez ya conectados en el servidor abrimos un archivo para editar.

    sudo nano /home/deploy/.bashrc

Dentro agregar debajo de las dos primeras líneas lo siguiente:

    export SECRET_KEY_BASE=LLAVE_OBTENIDA

Para finalizar con la configuración, reiniciamos el servicio de Nginx.

    sudo service nginx restart

## Deploy
**1. Comprobar que haya conexión entre git y el servidor:**

    cap production git:check

**2. Comprobar conexión a los directorios del servidor:**

    cap production deploy:check

**3. Deploy:**

    cap production deploy