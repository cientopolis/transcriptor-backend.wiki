### Requerimientos
- RVM (Ruby Version Manager)
```
#Instalar Ruby 2.4.10
rvm install ruby-2.4.10
```
- Apache 2+
- Phusion Passenger mod
- MySQL
- Openlink Virtuoso 7+ (en el [readme.md](https://github.com/openlink/virtuoso-opensource/tree/stable/7) del proyecto están los pasos para compilar dicha versión)

En esta guia vamos a colocar el codigo en `/var/www/html`

### Preparación

Nos movemos al directorio deseado
```
$ cd /var/www/html
```

Descargamos el codigo del Repositorio
```
$ git clone https://github.com/cientopolis/transcriptor-backend.git
```

Nos paramos sobre el directorio del proyecto
```
$ cd transcriptor-backend
```

### Configuracion del proyecto

Creamos un nuevo archivo de configuracion usando el de ejemplo y lo editamos
```
$ cp config/application.default.yml config/application.yml
$ nano config/application.yml
```

En la configuracion de metagame podemos usar el ambiente de prueba que tenemos montado en heroku con los siguientes datos
```
METAGAME_PROJECT_NAME: "cientopolis"
METAGAME_URL: "https://metagame-api.herokuapp.com"
METAGAME_TOKEN: "14a3685d8a4443eb8a6136a38e76a7e7" 
```

En el apartado de Datos Semanticos hay que configurar la conexión al servicio de Virtuoso
```
SEMANTIC_CONNECTOR: "virtuoso"
VIRTUOSO_HOST: "127.0.0.1"
VIRTUOSO_GRAPH: "http://transcriptor.com"
VIRTUOSO_USER: "demo"
VIRTUOSO_PASSWORD: "transcriptor"
```

En el archivo de configuracion del ambiente de produccion se pueden setear configuraciones del dominio del sitio, algunas claves de interes
```
Rails.application.routes.default_url_options[:host] #url base del sitio utilizado para generar path absolutos

config.action_mailer.smtp_settings #configuracion del mailer de la aplicacion

config.force_ssl #forzar a que el sitio trabaje con el protocolo HTTPS
```

Instalamos las dependencias del proyecto en modo productivo
```
$ bin/bundle install --deployment --without development test
```

Corremos las migraciones en modo productivo
```
$ bin/rake db:create db:migrate RAILS_ENV=production
```

Compilamos los archivos de las vistas de fromthepage
```
$ bin/rake assets:precompile
```

### Configuracion de Apache + Phusion Passenger mod

Creamos el archivo de configuracion de apache
```
$ sudo nano /etc/apache2/sites-available/transcriptor.conf
```

Agregamos el contenido
```
Listen 8080

<VirtualHost *:8080>
    ServerName localhost #reemplazar con el dominio

    # Tell Apache and Passenger where your app's 'public' directory is
    DocumentRoot /var/www/html/transcriptor-backend/public

    PassengerRuby /home/christian/.rvm/gems/ruby-2.3.4/wrappers/ruby #reemplazar con path obtenido usando el comando $ passenger-config about ruby-command

    # Relax Apache security settings
    <Directory /var/www/html/transcriptor-backend/public>
      Allow from all
      Options -MultiViews
      Require all granted
      # Uncomment this to run project in development mode
      # RailsEnv development
    </Directory>
</VirtualHost>
```
en este caso estamos configurando para que apache escuche en el puerto 8080, esto lo tenemos que hacer para que el frontend pueda convivir en el mismo servidor.
Hay que seguir investigando como hacer para que podamos utilizar el mismo puerto, tal vez con mod_proxy o mod_redirect.

Creamos un link simbólico a la configuración del sitio.
```
sudo ln -s /etc/apache2/sites-available/transcriptor.conf /etc/apache2/sites-available /etc/apache2/sites-enabled
```

Reiniciamos el servicio apache2
```
$ sudo systemctl restart apache2
```

#### Ingresamos al sitio por el puerto :8080

### Proximos pasos
- Instalar transcriptor-web en ambientes productivos ([guía](https://github.com/cientopolis/transcriptor-web/wiki/Despliegue-en-Ambientes-Productivos))

### Más Información
- [Deploying a Ruby app on a Linux/Unix production server](https://www.phusionpassenger.com/library/walkthroughs/deploy/ruby/ownserver/apache/oss/bionic/deploy_app.html)

