![Progreso enero 2023](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Portada%20Enero%202023.png)

# Índice 

__[SEMANA 6 (2/01/2023-8/01/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/_new#semana-6-2012023-8012023)__

* [Lecturas realizadas](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2023/_edit#lecturas-realizadas)

* [Búsqueda de información sobre Tensorflow y Pytorch](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2023/_edit#b%C3%BAsqueda-de-informaci%C3%B3n-sobre-tensorflow-y-pytorch)

__[SEMANA 7 (9/01/2023-15/01/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2023/_edit#semana-7-9012023-15012023)__

* [Búsqueda de información sobre YOLO (You Only Look Once)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2023/_edit#b%C3%BAsqueda-de-informaci%C3%B3n-sobre-yolo-you-only-look-once)

* [Lecturas realizadas](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2023/_edit#lecturas-realizadas-1)

* [Detección de objetos con YOLO y Pytorch](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2023/_edit#detecci%C3%B3n-de-objetos-con-yolo-y-pytorch)

__[SEMANA 8 (16/01/2023-22/01/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2023/_edit#semana-8-16012023-22012023)__

* [Deteccción de objetos con YOLO y TensorFlow](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2023/_edit#detecci%C3%B3n-de-objetos-con-yolo-y-tensorflow)

__[SEMANA 9 (23/01/2023-29/01/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2023/_edit#semana-9-23012023-29012023)__
* [Deteccción de objetos con YOLO y TensorFlow](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2023/_edit#detecci%C3%B3n-de-objetos-con-yolo-y-tensorflow-1)

## Semana 6 (2/01/2023-8/01/2023)
* #### Lecturas realizadas
  [Tomato Harvesting Arm Robot Manipulator; a Pilot Project](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/docs/Tomato%20Harvesting%20Arm%20Robot%20Manipulator%2C%20a%20Pilot%20Project.pdf)

  [Vision systems for harvesting robots: Produce detection and localization](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/docs/Vision%20systems%20for%20harvesting%20robots_Produce%20detection%20and%20localization.pdf)

* #### Búsqueda de información sobre Tensorflow y Pytorch
  En esta semana se buscó información sobre estas dos bibliotecas de código abierto. <br>
  Para ello se visitaron las páginas oficiales tanto de [TensorFlow](https://www.tensorflow.org/?hl=es-419) como de [PyTorch](https://pytorch.org). También se vieron una serie de vídeos entre los que se explicaba [¿Qué es TensorFlow?¿Cómo funciona?](https://www.youtube.com/watch?v=AV2DopzlwcQ), las principales diferencias entre estas dos bibliotecas [PyTorch o TensorFlow, ¿Cuál es la ideal para ti?](https://www.youtube.com/watch?v=Je09qqhmEm0), o los conceptos básicos sobre cómo poder crear [Tu primera red neuronal en PyThon Y TensorFlow](https://www.youtube.com/watch?v=iX_on3VxZzk) y cómo crear una [Red neuronal desde cero con Pytorch](https://www.youtube.com/watch?v=i8c_GRQ3H9E).

## Semana 7 (9/01/2023-15/01/2023)
* #### Búsqueda de información sobre YOLO (You Only Look Once)
  Dada la finalidad del proyecto, se requería que la detección de objetos se diera en tiempo real, por lo que se buscó información sobre *YOLO*, un sistema de código abierto que permitía esto a partir de una red neuronal convolucional para detectar objetos en imágenes. <br>

* #### Lecturas realizadas
  [You Only Look Once: Unified, Real-Time Object Detection](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/docs/You%20Only%20Look%20Once%20CVPR%202016%20paper.pdf)

* #### Detección de objetos con YOLO y Pytorch
  Después de realizar la lectura [You Only Look Once: Unified, Real-Time Object Detection](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/docs/You%20Only%20Look%20Once%20CVPR%202016%20paper.pdf) y de ver el [vídeo](https://www.youtube.com/watch?v=NM6lrxy0bxs&list=PLrrmP4uhN47Y-hWs7DVfCmLwUACRigYyT&t=360s) de la convención en el que se explican las mejoras implementadas en la detección de objetos debido a *YOLO*, intenté replicar con la webcam del ordenador portátil un programa en Python usando [OpenCV (Open Source Computer Vision Library)](https://opencv.org) en Pytorch, en el cual, partiendo del feed de la propia webcam, se descompone ese vídeo en imágenes o cuadros, alimentando a nuestra red neuronal (en este caso YOLO v3), que recibe esta detección y se procesa con OpenCV, que dibuja las cajas alrededor de los objetos que detecta en vivo. 

  Para ello, primero realicé la [instalación de OpenCV](https://geekytheory.com/opencv-en-linux/), instalé [Anaconda](https://www.anaconda.com/products/distribution) para poder crear un ambiente [pytorch_environment](https://github.com/RoboticsURJC/tfg-dcampoamor/tree/main/aux/pytorch/pytorch_environment) y así evitar problemas con las versiones de los paquetes. Utilizando de guía el vídeo [Detección de objetos con YOLO v3 y Pytorch](https://www.youtube.com/watch?v=G8WfsHek4vk), clonamos el [repositorio](https://github.com/puigalex/deteccion-objetos-video) con el código visto en el vídeo en nuestro directorio y seguimos los pasos que se muestran en el archivo [README.md](https://github.com/puigalex/deteccion-objetos-video#deteccion-de-objetos-en-video).

  Una vez seguidos todos los pasos, se probó a ejecutar el detector de objetos en vídeo con varios objetos como se puede ver en el vídeo [Prueba de deteccion de objetos en video pytorch](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/Pytorch/Prueba%20de%20deteccion%20de%20objetos%20en%20video%20pytorch.mp4). <br>

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/Pytorch/Prueba%20deteccion%20de%20objetos%20con%20pytorch.png)

  Y más tarde se probó a utilizar varias frutas simultáneamente para ver si las diferenciaba correctamente y detectaba todas las que se encontraban dentro del marco de la cámara.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/Pytorch/Prueba%20derteccion%20de%20frutas%20con%20pytorch.png)

## Semana 8 (16/01/2023-22/01/2023)
* #### Detección de objetos con YOLO y TensorFlow 
  Para poder comprobar las diferencias en un ejemplo práctico a la hora de detectar objetos entre PyTorch y TensorFlow, se procedió a intentar llevar a cabo la misma prueba de detección que en la [semana 7](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2023/_edit#detecci%C3%B3n-de-objetos-con-yolo-y-pytorch). <br>

  Se utilizó el vídeo [TensorFlow Object Detection | Realtime Object Detection with TensorFlow](https://www.youtube.com/watch?v=wh7_etX91ls) como guía, sin embargo, a pesar de habilitar un entorno nuevo en Anaconda para esta prueba, surgieron varios problemas de dependencias entre versiones, a pesar de intentar instalar varias versiones de TensorFlow.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Incompatibilidades%20TensorFlow%20v2_2.png)

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Incompatibilidades%20TensorFlow%20v2_9.png)

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Incompatibilidades%20TensorFlow%20v2_11.png)<br>
  Por ello, mientras buscaba la solución a estos problemas, se decidió utilizar el vídeo [Real-time YOLOv3 Object Detection for webcam and video using TensorFlow](https://www.youtube.com/watch?v=p44G9_xCM4I) para intentar poder llevar el ejemplo a cabo.

## Semana 9 (23/01/2023-29/01/2023)
* #### Detección de objetos con YOLO y TensorFlow 
  Se intentó replicar el ejemplo mediante el vídeo [Real-time YOLOv3 Object Detection for webcam and video using TensorFlow](https://www.youtube.com/watch?v=p44G9_xCM4I), sin embargo, en la instalación del archivo [requirements.txt](https://github.com/theAIGuysCode/Object-Detection-API/blob/master/requirements.txt) del [repositorio de GitHub](https://github.com/theAIGuysCode/Object-Detection-API) utilizado, surgieron de nuevo problemas con las compatibilidades tanto de TensorFlow como de Open CV.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/ERROR%20Requirements%20tensorflow.png)

  Este error se pudo resolver desinstalando e instalando TensorFlow de nuevo. Sin embargo, siguieron apareciendo errores de compatibilidades de la versión de Open CV requerida por el programa y la versión instalada.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/ERROR%20Open%20CV.png)

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Open%20CV%20version.png)


