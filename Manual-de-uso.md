# Inicio

Para iniciar se ha de tener encendida la base de datos y configurados los parámetros de los archivos ‘Conexión.txt’ y ‘Token.txt’ tal y como viene indicado en el manual de instalación. Para iniciar el servidor es necesario correr el archivo ‘Servidor.py’ con el comando (desde la carpeta src):
Python Servidor.py
Finalmente para conectarse abrir un navegador y escribir en la barra de direcciones:
http://localhost:5000/

# Extracción de repositorios
Para la extracción de repositorios desde la pantalla inicial hay que pulsar el botón extraer.
 
Desde la pantalla de extraer en el recuadro de ‘Url’ se ha de colocar la dirección de la pantalla principal del proyecto en Gitlab.
En caso de querer otro token de acceso a Gitlab distinto al provisto en el archivo ’Token.txt’ este ha de colocarse en el recuadro ‘Token privado’.

Una vez introducidos los datos, si todo va bien, una vez extraído el repositorio se cambiará a la pantalla de extracción correcta.
 
 
# Predicción de etiquetas
Para la predicción de etiquetas se requiere haber extraído algún repositorio, ya que se debe entrenar el clasificador con al menos un repositorio.
Para predecir desde la pantalla de inicio hay que dar al botón predecir, lo cual nos llevará a la pantalla de selección de modelo, en la cual podremos rellenar los distintos parámetros para entrenar un clasificador con unas características concretas o podremos, en caso de haberlo entrenado en otro momento dar al botón de ‘Cargar modelo’ lo que nos llevará a la pantalla de selección de un modelo ya entrenado. Una vez Introducidos los parámetros al dar al botón ‘Entrenar’ se iniciará el entrenamiento del modelo y una vez finalizado se pasará a la pantalla de predicción de etiquetas además de guardar el modelo entrenado en la base de datos. Los algoritmos MultinomialNB, SVM, KNN y Random Forest solo son capaces de predecir una etiqueta mientras que no se genere un modelo por etiqueta.
 
Desde la pantalla de selección de un modelo ya entrenado se puede escoger entre los modelos que ya se han entrenado para la predicción de las issues, pasando a la  pantalla de predicción de etiquetas.
 

En la pantalla de predicción de etiquetas se podrán introducir los parámetros requeridos para predecir la issue y dar al botón ‘Predecir’ para que nos muestre las etiquetas predichas una vez. También se puede desplegar la pestaña de ‘Detalles del modelo’ para ver los parámetros de entrenamiento del modelo que se está utilizando.

 
# Pantalla de error
En caso de algún error en la introducción de los datos saltará la pantalla de error, desde la cual podrás volver a la pantalla de inicio y empezar de nuevo.


