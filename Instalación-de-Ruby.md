1. **Cambio de usuario**

 `sudo su - deploy`

2. **Instalación de rbenv**
 
 `git clone https://github.com/sstephenson/rbenv.git ~/.rbenv`

3. **Configuración del archivo .bashrc**

 `nano ~/.bashrc` <- Abrir archivo

4. **Agregar al inicio del archivo .bashrc**

 `export PATH="$HOME/.rbenv/bin:$PATH"`

 `eval "$(rbenv init -)"`

5. **Volver a ejecutar el shell**

 `exec $SHELL`

6. **Instalación de ruby-build**

 `git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build`

7. **Elección de la versión de ruby, instalación y configuración**

 `rbenv install -l`

 `rbenv install 2.1.4`

 `rbenv global 2.1.4`

 `rbenv rehash`

 `ruby -v`

8. **Instalar gema bundler**

 `gem install bundler --no-ri --no-rdoc`

 `rbenv rehash`

9. **Salir de usuario Deploy**

 `exit`
