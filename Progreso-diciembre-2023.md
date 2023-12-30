![Progreso diciembre 2023](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Portada%20Diciembre%202023.png)

__[SEMANA 31 (04/12/2023-10/12/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2023#semana-31-04122023-10122023)__

* [Detección de objetos por python](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2023#detecci%C3%B3n-de-objetos-por-python)

__[SEMANA 32 (11/12/2023-17/12/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2023#semana-32-11122023-17122023)__

* [Elaboración de un programa de robot para alinear el robot con un plano]() 

* [Elaboración de la memoria](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2023#elaboraci%C3%B3n-de-la-memoria)

__[SEMANA 33 (25/12/2023-31/12/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2023#semana-33-25122023-31122023)__

* [Entrenamiento del modelo con mayor dataset](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2023#entrenamiento-del-modelo-con-mayor-dataset)
 
* [Elaboración de la memoria](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2023#elaboraci%C3%B3n-de-la-memoria)

## Semana 31 (04/12/2023-10/12/2023)
* ### Detección de objetos por python

  Ya que los errores al intentar ejecutar el programa **_train.py_** parecían indicar problemas con el etiquetado de las imágenes para el entrenamiento del modelo, sobre todo el error _IndexError: index 15 is out of bounds for dimension 4 with size 1_  , se volvió a etiquetar una parte de las imágenes mediante [labelImg](https://github.com/HumanSignal/labelImg) con la modalidad **YOLO** y asegurando que el archivo [classes.names](https://github.com/puigalex/deteccion-objetos-video/blob/master/data/custom/classes.names) del repositorio utilizado para esto [Detección de objetos en vídeo](https://github.com/puigalex/deteccion-objetos-video/tree/master) contuviera la única clase a etiquetar para este caso, es decir, "Fresa".

  ![classes names](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/classes%20names.png) 

  ![labelImg Fresa](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/labelImg%20Fresa.png)

  Después de etiquetar en total 432 imágenes, y de tener guardado en la carpeta _labels_ los archivos que contienen la información sobre las imágenes y las etiquetas, representando el número de la clase etiquetada, que para este caso, al haber únicamente una sola clase, este número será 0 y corresponderá a "Fresa", junto con las coordenadas en las que se ha marcado dentro de la imagen que existe una Fresa; se procederá a llevar a cabo la ejecución del resto de pasos desde el inicio para el entrenamiento del modelo.

  ![label Fresa](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/label%20imagen%20Fresa.png) 

  ![Proceso entrenamiento](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/Proceso%20entrenamiento.png)

  Hay que tener en cuenta que habrá que volver a cambiar de nombre a los archivos `data/custom/valid.txt` y `data/custom/train.txt` cuando estos se generen, y que en el archivo `/config/custom.data` habrá que intriducir el número de clases a detectar (en este caso 1).

  ![custom.data](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/custom%20data.png)

  Al intentar llevar a cabo el entrenamiento tras esto mediante el comando:

  ```
  python train.py --model_def config/yolov3-custom.cfg --data_config config/custom.data --pretrained_weights weights/darknet53.conv.74 --batch_size 2
  ```

  Comienza el entrenamiento, sin embargo, a mitad de este, sin ni siquiera terminar la primera época, aparece el error _PIL.UnidentifiedImageError: cannot identify image file 'data/custom/images/.gitkeep'_ . El archivo **.gitkeep** generalmente se coloca en un directorio vacío y su nombre es simplemente una convención. El contenido real del archivo puede ser vacío (sin contenido) o contener algún comentario para explicar por qué se está utilizando, lo que importa es que Git verá un archivo en el directorio y rastreará ese directorio, incluso si el archivo en sí mismo está vacío. Este error específico comentado se debe a que el archivo **'.gitkeep'** en el conjunto de datos, no es una imagen válida y está causando el error al intentar abrirlo con PIL.

  Para evitar este problema, se agregó una verificación antes de intentar cargar la imagen, modificando la parte del código donde se carga la imagen en `utils/datasets.py`  de la siguiente manera:

  ![Verificacion imagenes](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/Verificacion%20archivos%20imagenes.png)

  Este archivo modificado puede encontrarse en [dataset.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/deteccion-objetos-video/datasets.py)

  Tras este cambio, se llevó a cabo el entrenamiento de manera satisfactoria.

  ![Fin entrenamiento](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/Fin%20entrenamiento.png)

  Para el entrenamiento de este modelo se utilizó Darknet-53, una arquitectura de red neuronal convolucional utilizada en el framework Darknet, y más concretamente `darknet53.conv.74`, que hace referencia a las primeras 74 capas del modelo Darknet-53 preentrenado en pesos convolucionales, como parte de la inicialización de pesos para acelerar el proceso de entrenamiento y no entrenar YOLO desde cero.

  En el comando para el entrenamiento del modelo, en el apartado `batch_size` se introduce el número de imágenes que se va a querer pasar en cada una de las iteraciones de la red neuronal, para este caso, al estar entrenando el modelo con una tarjeta gráfica algo limitada, se decició pasar de dos imágenes en dos imágenes.

  Al terminar una época el entrenamiento, es decir, cada vez que el modelo ha visto y ha sido actualizado con todos los ejemplos de entrenamiento una vez, se genera un checkpoint en la carpeta `checkpoints` con los pesos de la red neuronal en ese punto en específico. Al estar configurado por defecto para que se entrene por 100 épocas, habrá 100 checkpoints al terminar el entrenamiento.

  ![checkpoints](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/checkpoints.png)

  Con esto, ya tenemos el modelo entrenado para detectar objetos, por lo que lo único que queda por hacer es correr la detección en vídeo con nuestras clases mediante el comando:

  ```
  python deteccion_video.py --model_def config/yolov3-custom.cfg --checkpoint_model checkpoints/yolov3_ckpt_99.pth --class_path data/custom/classes.names  --weights_path checkpoints/yolov3_ckpt_99.pth  --conf_thres 0.85
  ```

  En donde se utiliza el último checkpoint generado (yolov3_ckpt_99.pth), el nombre de las clases que va a tener que detectar, y que previamente hemos definido en el archivo `classes.names` , y el "threshold" o umbral, que por defecto se encuentra en 0.85, que se utiliza para decidir si una predicción de objeto es lo suficientemente confiable para ser considerada como una detección válida, y que en este caso se sitúa en el 85%.  

  Los vídeos de las pruebas de las detecciones en vídeo se encuentran en [Prueba detección fresa en video con foto.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/Prueba%20deteccion%20fresa%20en%20video%20con%20foto.mp4) donde se prueba la detección de fresas con una imagen en el móvil de una única fresa, y en [Prueba detección fresas en vídeo con foto.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/Prueba%20deteccion%20fresas%20en%20video%20con%20foto.mp4) donde se prueba la detección en una imagen en el móvil en la que aparecen varias fresas para comprobar cuantas de estas fresas es capaz de detectar.

  ![deteccion_video fresa en foto](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/deteccion_video%20fresa%20en%20foto.png)

  ![Deteccion fresa en video con foto](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/Deteccion%20fresa%20en%20video%20con%20foto.png)

  Al haber utilizado un dataset de pocas imágenes, es comprensible que en el segundo caso de detección no todas las fresas se lleguen a detectar o que puedan existir fallos de detección y se reconozcan momentáneamente objetos que no son fresas como tales, aunque también hay que tener en cuenta factores como el brillo de la pantalla del móvil en la que se muestran, el reflejo que esta pantalla pueda reflejar o las condiciones de luz de la habitación en las que se lleva a cabo esta prueba.

  Se cambió tanto el grosor del nombre de la clase a detectar como el threshold en OpenCV, ajustando el último argumento en las funciones `cv2.putText()` para que pudieran ser más legibles en el programa [deteccion_video.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/deteccion-objetos-video/deteccion_video.py), siendo en el código por defecto `5` y sustituyéndolo por `2`. 

  ![Grosor nombre clase OpenCV](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/Grosor%20nombre%20clase%20OpenCV.png)

  ![deteccion_video fresa con foto grosor cambiado](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/deteccion_video%20fresa%20con%20foto%20grosor%20cambiado.png)

## Semana 32 (11/12/2023-17/12/2023)
* ### Elaboración de un programa de robot para alinear el robot con un plano

  Para poder alinear el robot para que quede paralelo al plano base, o alguna otra configuración de alineación requerida, se debe calcular la posición de destino aplicando las rotaciones deseadas.

  A la hora de editar estas rotaciones, deben estar en el sistema de referencia “RPY”. Para ello se utilizan las funciones rotvec2rpy() y rpy2rotvec() para convertir de un sistema a otro, ya que el robot por defecto utiliza el sistema “vector de rotación”.
  
  ![script alinearRobot](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/script%20alinearRobot.jpeg)
  ![programa alinearRobot](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/programa%20alinearRobot.jpeg)

  La simulación de este programa [Alinear en base.urp](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/Alinear%20en%20base.urp), en el que se utiliza el script [alinearRobot.script](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/alinearrobot.script) puede verse en el [Alinear en base.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Alinear%20en%20base.mp4).

  Para poder alinear el robot con un plano vertical para poder partir desde ahí a recolectar las fresas se modificaron algunos parámetros del script [alinearRobot.script](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/alinearrobot.script) tal y como se muestra en el vídeo [Alinear en plano vertical](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Alinear%20en%20plano%20vertical.mp4).

  ![Robot alineado en plano vertical 1](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Robot%20alineado%20en%20plano%20vertical%201.png) ![Robot alineado en plano vertical 2](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Robot%20alineado%20en%20plano%20vertical%202.png)

* ### Elaboración de la memoria
   De manera paralela a la consecución de pruebas, se inició la elaboración de la [memoria](https://github.com/dcampoamor/tfg-dcampoamor/tree/dcampoamor_main/memoria) del trabajo.

## Semana 33 (25/12/2023-31/12/2023)
* ### Entrenamiento del modelo con mayor dataset
  Se etiquetaron más imágenes hasta llegar a las 1000, para poder llevar a cabo un entrenamiento del modelo mejor, teniendo una mayor precisión en sus detecciones, y de este modo poder evitar que puedan existir fallos de detección y se reconozcan momentáneamente objetos que no son fresas como tales. 

  ![custom images](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/custom%20images.png)
  ![custom labels](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/custom%20labels.png)

  Se repitieron los pasos para volver a entrenar el modelo con el dataset actual, teniendo en cuenta que al haber etiquetado imágenes nuevas,   obteniendo un error tipo _IndexError: index 0 is out of range_ , lo que indicaba que existía un problema con el archivo **yolov3-custom.cfg**, por lo que se borró y se volvió a repetir crear de la siguiente manera:

  ```
  bash create_custom_model 1
  ```
  Una vez solucionado esto, se ejecutó el siguiente comando en la carpeta `deteccionobj/deteccion-objetos-video`:

  ```
  python split_train_val.py
  ```
  Por lo que los archivos `data/custom/valid2.txt` y `data/custom/train2.txt` que se crearán serán nuevos, correspondiendo al estado actual del dataset, y por tanto teniendo que eliminar los archivos `data/custom/valid.txt` y `data/custom/train.txt` y renombrar los creados de esa misma forma.

  Tras este cambio, se llevó a cabo el entrenamiento de manera satisfactoria:
  ![Fin entrenamiento 1000 imgs](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/Fin%20entrenamiento%201000%20imagenes.png)

* ### Elaboración de la memoria
   De manera paralela a la consecución de pruebas, se inició la elaboración de la [memoria](https://github.com/dcampoamor/tfg-dcampoamor/tree/dcampoamor_main/memoria) del trabajo.
 