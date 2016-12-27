**1. Cambio a usuario postgres**

    sudo su - postgres

**2. Conexión a postgres**

    psql

**3. Creación de un rol/usuario igual al creado anteriormente**

    create user deploy;

**4. Creación de la base de datos con el nuevo rol/usuario como dueño**

    create database socialheart_prod owner deploy;

**5. Salir de psql y del usuario postgres**

```
\q
exit
```

**6. Probar la conexión a la base de datos con el usuario deploy**

```
sudo su - deploy
psql -d socialheart_prod
```

**7. Luego de conectarse, salir**

```
\q
exit
```