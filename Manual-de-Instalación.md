Para ejecutar este programa será necesario instalar los siguientes elementos:
Para empezar habrá que instalar Python, en mi caso tengo instalada la versión 3.8.0.
La página de descarga es: https://www.python.org/downloads/ y también te proveerán de manual de instalación en ella ( https://wiki.python.org/moin/BeginnersGuide/Download ).

Lo siguiente que será necesario es clonar o descargarte este repositorio, tras lo cual habrá que abrir un interprete de comandos en la carpeta del proyecto llamada lib, o bien ir hasta ella, y ejecutar el siguiente comando: _pip install -r requirements.txt_ o en caso de que no te deje ejecutar pip directamente: _python -m pip install -r requirements.txt_

También es necesario instalar una base de datos MySql, para esto hay varia alternativas:
* Puedes instalar Docker e importar la imagen que está en la carpeta lib (o descargarte una imagen de mysql y seguir los pasos de instalación de la otra opción). Para instalarse Docker aquí está el instalador https://hub.docker.com/editions/community/docker-ce-desktop-windows y aquí la guía de instalación https://docs.docker.com/docker-for-windows/install/
El comando para importar la imagen será desde un interprete de comandos en la carpeta lib: _docker import base.tar_ (La contraseña de la base de datos sería 'Contraseña1')
* En caso de querer instalar la base de datos MySql aquí está el link de la guía de instalación https://dev.mysql.com/doc/mysql-installation-excerpt/5.7/en/
Una vez instalado habrás de crear una cuenta con los permisos necesarios para crear las tablas y otra (o la misma si prefieres) con permisos para realizar inserciones y extracciones sobre la misma, el usuario y la contraseña de estas deberá colocarlos en el archivo 'Conexion.txt' en los apartados user y passwd entre comillas simples. En este archivo también habrás de rellenar los demás campos, el host habiendola instalado de forma local no hay problema, en caso de no hacerlo insertar la dirección IP de la máquina a la que te debás conectar. El puerto será en el que se esténm gestionando las peticiones de la base de datos.El parametro db no hay que cambiarlo ya que representa el esquema al que estamos accediendo. Para la creación de tablas con correr el archivo 'Creacion de tablas.sql' en tu base de datos basta. 

Ahora deberás genera un token de acceso en https://gitlab.com/profile/personal_access_tokens (Para lo cual necesitas tener cuenta en Gitlab) y meter ese token el el archivo Token.txt de la carpeta lib.

Finalmente ya que no puede generarse el programa si no hay ningún repositorio guardado lo que deberás hacer es dentro de la carpeta tst correr (habiendo encendido la base de datos o el proceso de docker correspondiente) el 'prueba de almacenamiento con clases.py' para que almacene por lo menos el proyecto de prueba de este tfg.
