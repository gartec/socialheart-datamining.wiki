1. **Remover el archivo "default" de sites-enabled**

 `sudo rm /etc/nginx/sites-enabled/default`

2. **Creación de un nuevo archivo y agregando la siguiente configuración**

 `sudo nano /etc/nginx/sites-available/socialheart`

 `upstream unicorn_socialheart {`

 `  server unix:/tmp/unicorn.socialheart.sock fail_timeout=0;`

 `}`

 `server {`

 `  listen 8080 default deferred;`

 `  server_name socialheart.espol.edu.ec;`

 `  root /opt/www/socialheart/current/public;`

 `  location ~ ^/assets/ {`

 `    gzip_static on;`

 `    expires max;`
 
 `    add_header Cache-Control public;`
 
 `  }`

 `  try_files $uri/index.html $uri @unicorn;`

 `  location @unicorn {`

 `    proxy_set_header Host $http_host;  `

 `    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`

 `    proxy_redirect off;`

 `    proxy_pass http://unicorn_socialheart;`
  }

 `  error_page 500 502 503 504 /500.html;`

 `  client_max_body_size 4G;`

 `  keepalive_timeout 10;`

 `}`

3. **Habilitación del sitio**

 `sudo ln -s /etc/nginx/sites-available/socialheart /etc/nginx/sites-enabled/socialheart`

4. **Inicio servicio Nginx**

 `sudo service nginx start`