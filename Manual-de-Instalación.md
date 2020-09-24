Para ejecutar este programa será necesario instalar los siguientes elementos:
Para empezar habrá que instalar Python, en mi caso tengo instalada la versión 3.8.0.
La página de descarga es: https://www.python.org/downloads/ y también se proveerá de manual de instalación en ella ( https://wiki.python.org/moin/BeginnersGuide/Download ).

Lo siguiente que será necesario es clonar o descargarse este repositorio, tras lo cual habrá que abrir un interprete de comandos en la carpeta del proyecto, o bien ir hasta ella, y ejecutar el siguiente comando: _pip install -r requirements.txt_ o en caso de que no deje ejecutar pip directamente: _python -m pip install -r requirements.txt_

Será necesario también correr los siguientes comandos: 
* En la localización _/Applications/Python\ 3.8/_ el comando _Install\ Certificates.command_
* En la localización lib python Stop.py

También es necesario instalar una base de datos MySql, para esto hay varias alternativas:
* Se puede instalar Docker e importar la imagen que está en la carpeta lib (o descargarse una imagen de mysql y seguir los pasos de instalación de la otra opción) (Has de tener instalado git lfs para que se clone la imágen). Para instalarse Docker aquí está el instalador https://hub.docker.com/editions/community/docker-ce-desktop-windows y aquí la guía de instalación https://docs.docker.com/docker-for-windows/install/
El comando para importar la imagen será desde un interprete de comandos en la carpeta lib: _docker load < base.tar_ (La contraseña de la base de datos sería 'Contraseña1')
* En caso de querer instalar la base de datos MySql aquí está el link de la guía de instalación https://dev.mysql.com/doc/mysql-installation-excerpt/5.7/en/

Una vez instalado se deberá de crear una cuenta con los permisos necesarios para crear las tablas y otra (o la misma si prefieres) con permisos para realizar inserciones y extracciones sobre la misma, el usuario y la contraseña de estas deberá colocarse en el archivo 'Conexion.txt' en los apartados user y passwd entre comillas simples. En este archivo también se debe rellenar los demás campos, el host habiendola instalado de forma local no hay problema, en caso de no hacerlo insertar la dirección IP de la máquina a la que se haya que conectar. El puerto será en el que se estén gestionando las peticiones de la base de datos. El parametro db no hay que cambiarlo ya que representa el esquema al que estamos accediendo. Para la creación de tablas con correr el archivo 'Creacion de tablas.sql' en tu base de datos basta. 

Finalmente se deberá genera un token de acceso en https://gitlab.com/profile/personal_access_tokens (Para lo cual se necesita tener cuenta en Gitlab) y meter ese token en el archivo Token.txt de la carpeta lib.

Ahora para correr el programa se necesita tener activa la base de datos, desde la carpeta src correr el archivo 'Servidor.py' con el comando _python Servidor.py_ y desde un navegador abrir _localhost:5000/_ (en caso de no estar ejecutando en local cambiar localhost por la dirección del dispositivo)