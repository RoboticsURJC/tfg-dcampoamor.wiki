![Progreso abril 2023](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Portada%20Abril%202023.png)

__[SEMANA 16 (03/04/2023-09/04/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/_new)__
* [Detección de objetos en imágenes con TensorFlow](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/_new)

## Semana 16 (03/04/2023-09/04/2023)
* ### Detección de objetos en imágenes con TensorFlow
  Después de intentar acceder en el código [trainer.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_img_environment/deteccion_objetos/object_detection/trainer.py) y [train.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_img_environment/deteccion_objetos/object_detection/train.py) a los tensores en los que se guardaban los datos de pérdida y precisión, entre otros para poder realizar gráficas durante el entrenamiento del modelo, obteniendo únicamente en estos intentos gráficas en blanco, por lo que se decidió paralelamente intentar comenzar de nuevo tomando de base otros foros y repositorios distintos de GitHub.

  Por lo que se intentaron seguir los pasos explicados tanto en [TensorFlow Object Detection](https://www.youtube.com/watch?v=2yQqg_mXuPQ) como en [TensorFlow-Object-Detection-API-Tutorial-Train-Multiple-Object](https://github.com/EdjeElectronics/TensorFlow-Object-Detection-API-Tutorial-Train-Multiple-Objects-Windows-10).

  Se consiguió replicar los resultados obtenidos en el ejemplo de [TensorFlow Object Detection](https://www.youtube.com/watch?v=2yQqg_mXuPQ), sin embargo, las fresas no eran uno de los objectos pre entrenados y recogidos en el archivo coco.names, por lo que seguía siendo necesario el entrenamiento del modelo escogido.

