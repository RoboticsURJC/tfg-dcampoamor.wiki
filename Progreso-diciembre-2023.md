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

 