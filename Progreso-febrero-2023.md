![Portada febrero 2023](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Potada%20Febrero%202023.png)

# Índice 

__[SEMANA 10 (1/02/2023-5/02/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2023#semana-10-1022023-5022023)__

* [Deteccción de objetos con YOLO y TensorFlow](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2023#detecci%C3%B3n-de-objetos-con-yolo-y-tensorflow)

__[SEMANA 11 (6/02/2023-12/02/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2023#semana-11-6022023-12022023)__

* [Deteccción de objetos con YOLO y TensorFlow](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2023/_edit#detecci%C3%B3n-de-objetos-con-yolo-y-tensorflow-1)

* [Detección de objetos en imágenes con TensorFlow](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2023#detecci%C3%B3n-de-objetos-en-im%C3%A1genes-con-tensorflow)

__[SEMANA 12 (13/02/2023-19/02/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2023#semana-12-13022023-19022023)__

* [Detección de objetos en imágenes con TensorFlow](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2023#detecci%C3%B3n-de-objetos-en-im%C3%A1genes-con-tensorflow-1)

__[SEMANA 13 (27/02/2023-5/03/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2023#semana-13-27022023-5032023)__

* [Detección de objetos en imágenes con TensorFlow](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2023#detecci%C3%B3n-de-objetos-en-im%C3%A1genes-con-tensorflow-2)

## Semana 10 (1/02/2023-5/02/2023)

* ### Detección de objetos con YOLO y TensorFlow 
  Se llevó a cabo la búsqueda de varios repositorios de GitHub en los que se explicase y se viera algún ejemplo sobre como detectar objetos con YOLO y TensorFlow con una cámara en tiempo real. 
  
  En el caso del repositorio [YOLO Webcam Object Detection](https://github.com/AlbertSuarez/yolo-webcam-object-detection/blob/master/README.md) se siguieron los pasos del README.md hasta llegar a la última instrucción, en la que finalmente se ejecuta el programa:

  ```
  python3 -m src [--model MODEL_NAME --device_id DEVICE_ID]
  ```
  Donde `tiny-yolo-voc` es el modelo predeterminado para obtener un mejor rendimiento sin GPU y `0` es la identificación del dispositivo predeterminado (webcam) integrado en el ordenador.

  Llegados a este punto se obtuvieron varios fallos al respecto tras intentar variar las opciones del comando de código, siendo imposible poder llegar a replicar el ejemplo con éxito.

  Se intentó utilizar la instrucción con corchetes utilizando los argumentos por defecto.

  ![Instruccion con corchete](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Instruccion%20con%20corchete.png)

  Sin corchetes y con los argumentos por defecto.

  ![Instruccion sin corchete](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Instruccion%20sin%20corchetes.png)
  ![Instruccion sin corchete_2](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Instruccion%20sin%20corchete_2.png)

  Y finalmente sin corchetes y sin argumentos para probar si al no incluir argumentos, el comando utilizaba los argumentos por defecto, y todo esto sin éxito.

  ![Instruccion sin argumento](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Instruccion%20sin%20argumento.png)
  ![Instruccion sin argumento_2](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Instruccion%20sin%20argumento_2.png)

  Se intentó reinstalar tensorflow siguiendo la guía [How to Install and Use TensorFlow on Ubuntu 22.04](https://linuxhint.com/install-tensorflow-ubuntu/), consiguiendo esto, tal y como se muestra en la imagen, en la que se prueba que la instalación se haya realizado con éxito.
  
  ![Testing TF](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/test/Testing%20TF.png)

  Una vez instalado correctamente tensorflow y comprobado se reintentó replicar el repositorio [YOLO Webcam Object Detection](https://github.com/AlbertSuarez/yolo-webcam-object-detection/blob/master/README.md) con el mismo resultado que las primeras veces.

  Tras la búsqueda de otros repositorios en los que también se encontraron problemas similares a la hora de ejecutar los programas en python para la deteccion mediante una webcam de objetos, se intentó replicar [Tensorflow-Object-Detection-with-Tensorflow-2.0](https://github.com/TannerGilbert/Tensorflow-Object-Detection-with-Tensorflow-2.0) y tras comprobar que todo estaba instalado correctamente como se muestra en la imagen y cómo indica el repositorio, se intentó ejecutar el programa en Python para detección de objetos mediante webcam.

  ![Test Instalacion](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/test/Python%20Package%20Installation%20Test%20TF.png) 

  Sin embargo, a la hora de ejecutar el programa [detect_from_webcam.py](https://github.com/TannerGilbert/Tensorflow-Object-Detection-with-Tensorflow-2.0/blob/master/detect_from_webcam.py) se obtuvo el siguiente resultado:

  ![Problemas librerias TF](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Problemas%20con%20librerias%20TF.png)

  Siendo los mensajes *Could not load dynamic library 'libnvinfer.so.7'; dlerror: libnvinfer.so.7: cannot open shared object file: No such file or directory*, *Could not load dynamic library 'libnvinfer_plugin.so.7'; dlerror: libnvinfer_plugin.so.7: cannot open shared object file: No such file or directory* y *TF-TRT Warning: Cannot dlopen some TensorRT libraries* los mismos mensajes obtenidos al intentar replicar los ejemplos de otros repositorios con el mismo fin.

## Semana 11 (6/02/2023-12/02/2023)

* ### Detección de objetos con YOLO y TensorFlow 
  Se intentó replicar esta vez un nuevo repositorio [YOLO Object Detection](https://github.com/amirzenoozi/yolo-tf2-object-detection), en el que tras copiar el repositorio, al ir a instalar el documento [requirements.txt](https://github.com/amirzenoozi/yolo-tf2-object-detection/blob/main/requirements.txt) del mismo, se obutvieron los siguientes inconvenientes:

  Error en un subproceso debido a que no se ejecutó de manera correcta una de las dependencias, más concretamente debido a la librería de python *numpy*.

  ![Instalacion dependencias](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Instalacion%20dependencias.png)
  ![Error numpy](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Error%20numpy.png)

  Al comprobar que esto se debía a que la versión requerida en el documento [requirements.txt](https://github.com/amirzenoozi/yolo-tf2-object-detection/blob/main/requirements.txt) no estaba soportada en la versión 3.10 de python, como se puede observar en la siguiente imagen, se intentó instalar versiones anteriores que sí que pudieran ejecutar el archivo para poder seguir intentando replicar el ejemplo del repositorio.

  ![Instalacion numpy](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Instalacion%20numpy.png)
  
  Tras instalar la versión 3.6 y después probar con la versión 3.8 de python, los resultados al intentar instalar el archivo, fueron los mismos para ambos casos, siguiendo teniendo errores en subprocesos.

  ![Instalacion python3.6](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Instalacion%20python3_6.png)
  ![Instalacion python3.8](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Instalacion%20python3_8.png)

  ![Error subprocesos](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Error%20subproceso.png)
  
* ### Detección de objetos en imágenes con TensorFlow

  Por lo tanto, se decidió intentar crear de nuevo un entorno de Anaconda para evitar estos problemas desde el inicio y empezar a probar a detectar únicmente objetos en imágenes, y no en tiempo real mediante la webcam.
  
  Para esto, se decidió seguir los pasos del repositorio de [deteccion_objetos](https://github.com/puigalex/deteccion_objetos) que se basa en la configuración *faster_rcnn_resnet101_coco* de los [modelos de detección de objetos](https://github.com/tensorflow/models/tree/master/research/object_detection) de [tensorflow](https://github.com/tensorflow).

  Se llevó a cabo el etiquetado de las imágenes mediante la herramienta [labelImg](https://github.com/heartexlabs/labelImg) y se prepararon las carpetas correspondientes y los archivos de configuración para poder llevar esto a cabo sin ningún problema.

  Se convirtieron los archivos **xml** a **csv**, para esto se utilizaron los siguientes comandos:

  ```
  python xml_a_csv.py --input=img_test --output=test
  ```
  ```
  python xml_a_csv.py --input=img_entrenamiento --output=entrenamiento
  ```
  Después de esto, se proceció a pasar los archivos **cvs** a **tf**. 
  ```
  python csv_a_tf.py --csv_input=CSV/test.csv --output_path=TFRecords/test.record --images=images
  ```
  ```
  python csv_a_tf.py --csv_input=CSV/entrenamiento.csv --output_path=TFRecords/entrenamiento.record --images=images
  ```
  Con estos archivos **".record"** tenemos ya lista toda la información para poder entrenar el algoritmo.

## Semana 12 (13/02/2023-19/02/2023)

* ### Detección de objetos en imágenes con TensorFlow
  Se entrenó el modelo siguiendo los pasos indicados en el repositorio. Se puede observar en la siguiente imagen como al iniciar este entrenamiento la pérdida era demasiado alta y existían demasiadas fluctuaciones.
  ```
  python object_detection/train.py --logtostderr --train_dir=train --pipeline_config_path=modelo/faster_rcnn_resnet101_coco.config
  ```
  ![Primeros pasos entrenamiento TF](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/Primeros%20pasos%20del%20entrenamiento_TF.png)

  Durante una hora aproximadamente se dejó al modelo entrenar, cortándolo alrededor del paso 1400, a pesar de que este entrenamiento estuviera programado para llegar hasta los 20000 pasos. 

  ![Limite de pasos modelo 200k](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/Limite%20de%20pasos%20modelo%20200k.png)

  Sin embargo, el hecho de tratarse de un ejemplo y poder observar que la pérdida era inferior a 1, lo que se podía entender como una pérdida baja, llevaron a la decisión de parar el entrenamiento. <br><br>
 ![loss inicial](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/loss%20inicial_TF.png)
 ![Pasos finales entrenamiento TF](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/Pasos%20finales%20del%20entrenamiento_TF.png)
  
  Al haber terminado el entrenamiento en un paso intermedio y no en el último programado como se ha mencionado anteriormente, se utilizará el último checkpoint disponible, en este caso el del paso 1337, para 'congelar' el modelo, es decir, convertir este checkpoint en un modelo final y de esta manera poder generar predicciones.

  ```
  python object_detection/export_inference_graph.py --input_type image_tensor --pipeline_config_path modelo/faster_rcnn_resnet101_coco.config --trained_checkpoint_prefix train/model.ckpt-2877 --output_directory modelo_congelado
  ```
  ![Checkpoints TF](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/checkpoints_TF.png)

  Después de obtener este archivo para generar predicciones y ejecutar el comando indicado con el programa para la detección en imágenes, finalmente lo ejecutamos: 

  ```
  python object_detection/object_detection_runner.py
  ```
  Obteniendo el siguiente error:
  
  ![ImportError_no module named objec detection](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/ImportError_no%20module%20named%20object%20detection.png)

  Para poder obtener los resultados de estas predicciones por parte del algoritmo, tendremos que subsanar el error reportado, para lo que deberemos introducir en el directorio el siguiente comando:

  ```
  export PYTHONPATH=$PYTHONPATH:pwd:pwd/slim
  ```
  Después de llevar a cabo esto y volver a ejecutar el programa, podremos observar cómo se prueba finalmente el algoritmo. en este caso se utilizaron 5 imágenes de diferentes tamaños.

  |                                                                                                            |   Tamaño (píxeles) | 
  |:----------------------------------------------------------------------------------------------------------:| :-----------------:|
  | [Tigre 1](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_img_environment/deteccion_objetos/img_pruebas/download.jpeg) |       301x167      |
  | [Tigre 2](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_img_environment/deteccion_objetos/img_pruebas/download%20(1).jpeg)|  225x225      |
  | [Tigre 3](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_img_environment/deteccion_objetos/img_pruebas/images.jpeg)|      324x156          |
  | [Tigre 4](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_img_environment/deteccion_objetos/img_pruebas/images%20(1).jpeg)|    260x194      |
  | [Tigre 5](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_img_environment/deteccion_objetos/img_pruebas/images%20(2).jpeg)|    300x168      | 

  ![deteccion de tigres en imagenes TF](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/deteccion%20de%20tigres%20en%20im%C3%A1genes.png)

  ![Posicion tigres en img](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/Posicion%20tigres%20en%20imagenes.png)

  ![tigre_1](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tigre_1.jpeg)
  ![tigre_2](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tigre_2.jpeg)
  ![tigre_3](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tigre_3.jpeg)
  ![tigre_4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tigre_4.jpeg)
  ![tigre_5](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tigre_5.jpeg)

## Semana 13 (27/02/2023-5/03/2023)

* ### Detección de objetos en imágenes con TensorFlow
  Tras obtener los resultados anteriores, se procedió a analizar algunos de los datos obtenidos, así como los de las imágenes utilizadas para el aprendizaje del modelo y su uso en la detección.

  Después del etiquetado de las imágenes y de la obtención de los archivos csv a partir de estos xml, se puede observar en los archivos [entrenamiento.csv](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_img_environment/deteccion_objetos/CSV/entrenamiento.csv) y [test.csv](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_img_environment/deteccion_objetos/CSV/test.csv) que se siguió una distribución de los datos aproximadamente del 70:30 **(70% datos de entrenamiento y 30% datos de prueba)** a partir de los cuales se entrenó ese 70% con uno de los algoritmos y los respectivos parámetros escogidos y mediamos su rendimiento usando el 30% restante de los datos.

  | Imágenes usadas en entrenamiento |      Imágenes usadas en test     |  Número total de imágenes |
  | :-------------------------------:| :-------------------------------:|  :-----------------------:|
  |               594                |               218                |             812           |
  
  ![Imagenes totales](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/Imagenes%20totales%20xlsm.png)
   
  Entre las imágenes utilizadas para el entrenamiento del modelo podemos observar que se utilizan diversos tamaños de imagen, pero las que más se repiten son las imágenes de 500x333, 500x375, 500x500 y 500x334 píxeles.

  ![Imagenes entrenamiento](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/Imagenes%20entrenamiento%20xlsm.png)

  | Píxeles (width x height) | Número de imágenes |   
  | :-----------------------:| :-----------------:|
  |          500x333         |         100        |
  |          500x375         |         91         |
  |          500x500         |         21         |
  |          500x334         |         21         |

  Para las imágenes utilizadas como dato de prueba, se utilizaron otras 218 imágenes diferentes a las utilizadas para el entrenamiento, siendo esta la distribución de las imágenes en función de sus píxeles:

  ![Imagenes test](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/Imagenes%20test%20xlsm.png)

  | Píxeles (width x height) | Número de imágenes |   
  | :-----------------------:| :-----------------:|
  |          500x375         |         36         |
  |          500x333         |         34         |
  |          500x334         |         16         |

  Una vez analizadas las imágenes utilizadas para el entrenamiento y el test del modelo, se volvió a entrenar este a partir del último checkpoint disponible para comprobar si gracias a un mayor número de pasos, su pérdida disminuía y el % de aciertos era mayor que en los primeros 1337 pasos. 
  
  ![Primeros pasos del reentrenamiento ](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/Primeros%20pasos%20del%20entrenamiento_TF_v2.png)

  ![Pasos finales reentrenamiento](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/Pasos%20finales%20del%20entrenamiento_TF_v2.png)

  Se volvió a cortar el entrenamiento en el paso 2945, siendo el último checkpoint disponible el del paso 2877 con una pérdida de 0.222.
 
  ![Checkpoint](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/Ultimo%20checkpoint%20entrenamiento%20v2.png)

  ![Checkpoints disponibles](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/checkpoints_TF_v2.png)

  Tal y como se hizo la primera vez, para poder congelar el modelo, se volvió a utilizar el comando correspondiente, siendo _model.ckpt-2877_ esta vez el último checkpoint disponible.
  Una vez congelado el modelo, se volvieron a utilizar las mismas imágenes de prueba que en la primera vez, obteniendo esta segunda un mejor resultado en cuanto a la detección y al % de acierto:

  ![tigre_1_v2](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/src/examples/TensorFlow/tigre_1_v2.jpeg)
  ![tigre_2_v2](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/src/examples/TensorFlow/tigre_2_v2.jpeg)
  ![tigre_3_v2](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/src/examples/TensorFlow/tigre_3_v2.jpeg)
  ![tigre_4_v2](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/src/examples/TensorFlow/tigre_4_v2.jpeg)
  ![tigre_5_v2](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/src/examples/TensorFlow/tigre_5_v2.jpeg)