![Progreso abril 2023](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Portada%20Abril%202023.png)

__[SEMANA 16 (03/04/2023-09/04/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/_new)__
* [Detección de objetos en imágenes y webcam con TensorFlow](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/_new)

  - [ssd_mobilenet_v2_320x320_coco17_tpu-8](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abril-2023/_edit#ssd_mobilenet_v2_320x320_coco17_tpu-8)
  - [efficientdet_d4_coco17_tpu-32](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abril-2023/_edit#efficientdet_d4_coco17_tpu-32)
  - [faster_rcnn_resnet50_v1_640x640_coco17_tpu-8](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abril-2023/_edit#faster_rcnn_resnet50_v1_640x640_coco17_tpu-8)

## Semana 16 (03/04/2023-09/04/2023)
* ### Detección de objetos en imágenes y webcam con TensorFlow
  Después de intentar acceder en el código [trainer.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_img_environment/deteccion_objetos/object_detection/trainer.py) y [train.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_img_environment/deteccion_objetos/object_detection/train.py) a los tensores en los que se guardaban los datos de pérdida y precisión, entre otros para poder realizar gráficas durante el entrenamiento del modelo, obteniendo únicamente en estos intentos gráficas en blanco, por lo que se decidió paralelamente intentar comenzar de nuevo tomando de base otros foros y repositorios distintos de GitHub.

  Por lo que se intentaron seguir los pasos explicados tanto en [TensorFlow Object Detection](https://www.youtube.com/watch?v=2yQqg_mXuPQ) como en [TensorFlow-Object-Detection-API-Tutorial-Train-Multiple-Object](https://github.com/EdjeElectronics/TensorFlow-Object-Detection-API-Tutorial-Train-Multiple-Objects-Windows-10).

  Se consiguió replicar los resultados obtenidos en el ejemplo de [TensorFlow Object Detection](https://www.youtube.com/watch?v=2yQqg_mXuPQ) tanto de detección en imágenes como a través de la webcam gracias a los archivos [Detector.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_object_detection/Detector.py) y [run_me.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_object_detection/run_me.py).

  Se probaron varios modelos pre-entrenados sobre la imagen test [0.jpeg](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_object_detection/test/0.jpeg) y a través de la webcam con los siguientes resultados:
  ![0.jpeg](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_object_detection/test/0.jpeg)

  * #### ssd_mobilenet_v2_320x320_coco17_tpu-8
    _En imágenes:_

    ![ssd_mobilenet_v2_320x320_coco17_tpu-8](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_object_detection/ssd_mobilenet_v2_320x320_coco17_tpu-8.jpeg)  

    _En webcam:_ [webcam ssd_mobilenet_v2_320x320_coco17_tpu-8.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_object_detection/webcam%20ssd%20mobilenet%20v2%20320x320%20coco17%20tpu-8.mp4)

    ![webcam ssd_mobilenet_v2_320x320_coco17_tpu-8.png](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_object_detection/webcam%20ssd_mobilenet_v2_320x320_coco17_tpu-8.png)

  * #### efficientdet_d4_coco17_tpu-32
    _En imágenes:_  

    ![efficientdet_d4_coco17_tpu-32](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_object_detection/efficientdet_d4_coco17_tpu-32.jpeg)

    _En webcam:_ [webcam efficientdet_d4_coco17_tpu-32.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_object_detection/webcam%20efficientdet_d4_coco17_tpu-32.mp4)

    ![webcam%20efficientdet_d4_coco17_tpu-32.png](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_object_detection/webcam%20efficientdet_d4_coco17_tpu-32.png)

  * #### faster_rcnn_resnet50_v1_640x640_coco17_tpu-8
    _En imágenes:_

    ![faster_rcnn_resnet50_v1_640x640_coco17_tpu-8.jpeg](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_object_detection/faster_rcnn_resnet50_v1_640x640_coco17_tpu-8.jpeg)

    _En webcam:_ [webcam faster_rcnn_resnet50_v1_640x640_coco17_tpu-8.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_object_detection/webcam%20faster_rcnn_resnet50_v1_640x640_coco17_tpu-8.mp4)

    ![webcam%20faster_rcnn_resnet50_v1_640x640_coco17_tpu-8.png](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_object_detection/webcam%20faster_rcnn_resnet50_v1_640x640_coco17_tpu-8.png)

  Sin embargo, las fresas no eran uno de los objectos pre-entrenados y recogidos en el archivo [coco.names](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_object_detection/coco.names), por lo que seguía siendo necesario el entrenamiento del modelo escogido.

