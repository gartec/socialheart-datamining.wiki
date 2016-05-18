1. **Cambio de usuario**

 `sudo su - deploy`

2. **Instalación de rbenv**
 
 `git clone https://github.com/sstephenson/rbenv.git ~/.rbenv`

3. **Configuración del archivo .bashrc**

 **Abrir archivo:** `nano ~/.bashrc`

 **Agregar al inicio del archivo .bashrc:**

 `export PATH="$HOME/.rbenv/bin:$PATH"`

 `eval "$(rbenv init -)"`

 **Volver a ejecutar el shell:** `exec $SHELL`

4. **Instalación de ruby-build**

 `git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build`

5. **Elección de la versión de ruby, instalación y configuración**

 `rbenv install -l`

 `rbenv install 2.2.1`

 `rbenv global 2.2.1`

 `rbenv rehash`

6. **Instalar gema bundler**

 `gem install bundler --no-ri --no-rdoc`

 `rbenv rehash`

7. **Salir de usuario Deploy**

 `exit`
