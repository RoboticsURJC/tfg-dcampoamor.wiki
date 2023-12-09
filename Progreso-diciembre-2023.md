![Progreso diciembre 2023](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Portada%20Diciembre%202023.png)

__[SEMANA 31 (04/12/2023-10/12/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2023#semana-31-04122023-10122023)__

* [Detección de objetos por python](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2023#detecci%C3%B3n-de-objetos-por-python)

## Semana 31 (04/12/2023-10/12/2023)
* ### Detección de objetos por python

  Ya que los errores al intentar ejecutar el programa **_train.py_** parecían indicar problemas con el etiquetado de las imágenes para el entrenamiento del modelo, sobre todo el error _IndexError: index 15 is out of bounds for dimension 4 with size 1_  , se volvió a etiquetar una parte de las imágenes mediante [labelImg](https://github.com/HumanSignal/labelImg) con la modalidad **YOLO** y asegurando que el archivo [classes.names](https://github.com/puigalex/deteccion-objetos-video/blob/master/data/custom/classes.names) del repositorio utilizado para esto [Detección de objetos en vídeo](https://github.com/puigalex/deteccion-objetos-video/tree/master) contuviera la única clase a etiquetar para este caso, es decir, "Fresa".

  ![classes names](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/classes%20names.png) 

  ![labelImg Fresa](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/labelImg%20Fresa.png)

  Después de etiquetar en total 432 imágenes, y de tener guardado en la carpeta _labels_ los archivos que contienen la información sobre las imágenes y las etiquetas, representando el número de la clase etiquetada, que para este caso, al haber únicamente una sola clase, este número será 0 y corresponderá a "Fresa", junto con las coordenadas en las que se ha marcado dentro de la imagen que existe una Fresa; se procederá a llevar a cabo la ejecución del resto de pasos desde el inicio para el entrenamiento del modelo.

  ![label Fresa](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/label%20imagen%20Fresa.png) 

  ![Proceso entrenamiento](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/Proceso%20entrenamiento.png)

  Hay que tener en cuenta que habrá que volver a cambiar de nombre a los archivos `data/custom/valid.txt` y `data/custom/train.txt` cuando estos se generen.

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
 