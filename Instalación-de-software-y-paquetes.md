1. **Instalación de paquetes necesarios**
  
 `sudo aptitude -y install git-core curl build-essential zlib1g-dev libssl-dev libreadline-dev libxml2-dev libxslt1-dev libcurl4-openssl-dev nodejs postgresql postgresql-server-dev-9.3 python-software-properties`

2. **Instalación Nginx ppa, update e instalación de Nginx**

 `sudo add-apt-repository ppa:nginx/stable`

 `sudo aptitude update`

 `sudo aptitude -y install nginx`

3. **Creación de usuario para correr la aplicación**

 `sudo adduser deploy --disabled-password`

4. **Creación de archivo .ssh para autenticación por llave pública**

 `sudo mkdir /home/deploy/.ssh`

 `sudo chown -R deploy /home/deploy/.ssh`

 `sudo chgrp -R deploy /home/deploy/.ssh`

 `sudo chmod -R 700 /home/deploy/.ssh`

5. **Copia de llave pública a las llaves autorizadas del usuario Deploy**

 `sudo cp ~/.ssh/authorized_keys /home/deploy/.ssh/authorized_keys`

 `sudo chown deploy /home/deploy/.ssh/authorized_keys`

 `sudo chgrp deploy /home/deploy/.ssh/authorized_keys`

6. **Creación de directorio para hacer deploy de la aplicación**

 `sudo mkdir -p /opt/www/testapp`

 `sudo chown -R deploy /opt/www/testapp`

 `sudo chgrp -R deploy /opt/www/testapp`

 `sudo chmod -R 775 /opt/www/testapp`