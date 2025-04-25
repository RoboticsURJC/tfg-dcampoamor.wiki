![Progreso abril 2023](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Portada%20Abril%202023.png)

__[SEMANA 16 (03/04/2023-09/04/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abril-2023#semana-16-03042023-09042023)__
* [Detección de objetos en imágenes y webcam con TensorFlow](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abril-2023#detecci%C3%B3n-de-objetos-en-im%C3%A1genes-y-webcam-con-tensorflow)

  - [ssd_mobilenet_v2_320x320_coco17_tpu-8](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abril-2023#ssd_mobilenet_v2_320x320_coco17_tpu-8)
  - [efficientdet_d4_coco17_tpu-32](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abril-2023#efficientdet_d4_coco17_tpu-32)
  - [faster_rcnn_resnet50_v1_640x640_coco17_tpu-8](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abril-2023#faster_rcnn_resnet50_v1_640x640_coco17_tpu-8)

__[SEMANA 17 (10/04/2023-16/04/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abril-2023#semana-17-10042023-16042023)__
* [Detección de objetos en webcam con TensorFlow con modelos no pre-entrenados](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abril-2023#detecci%C3%B3n-de-objetos-en-webcam-con-tensorflow-con-modelos-no-pre-entrenados)

__[SEMANA 18 (17/04/2023-23/04/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abril-2023#semana-18-17042023-23042023)__
* [Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abril-2023#detecci%C3%B3n-de-objetos-en-webcam-con-tensorflow-con-modelos-no-pre-entrenados-1)

__[SEMANA 19 (24/04/2023-30/04/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abril-2023#semana-19-24042023-30042023)__
* [Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abril-2023#detecci%C3%B3n-de-objetos-en-webcam-con-tensorflow-con-modelos-no-pre-entrenados-2)

## Semana 16 (03/04/2023-09/04/2023)
* ### Detección de objetos en imágenes y webcam con TensorFlow
  Después de intentar acceder en el código [trainer.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_img_environment/deteccion_objetos/object_detection/trainer.py) y [train.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_img_environment/deteccion_objetos/object_detection/train.py) a los tensores en los que se guardaban los datos de pérdida y precisión, entre otros para poder realizar gráficas durante el entrenamiento del modelo, obteniendo únicamente en estos intentos gráficas en blanco, por lo que se decidió paralelamente intentar comenzar de nuevo tomando de base otros foros y repositorios distintos de GitHub.

  Por lo que se intentaron seguir los pasos explicados tanto en [TensorFlow Object Detection](https://www.youtube.com/watch?v=2yQqg_mXuPQ) basado en el repositorio de GitHub [Real time object detection CPU](https://github.com/haroonshakeel/real_time_object_detection_cpu) como en [TensorFlow-Object-Detection-API-Tutorial-Train-Multiple-Object](https://github.com/EdjeElectronics/TensorFlow-Object-Detection-API-Tutorial-Train-Multiple-Objects-Windows-10).

  Se consiguió replicar los resultados obtenidos en el ejemplo de [TensorFlow Object Detection](https://www.youtube.com/watch?v=2yQqg_mXuPQ) tanto de detección en imágenes como a través de la webcam gracias a los archivos [Detector.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_object_detection/Detector.py) y [run_me.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/examples/TensorFlow/tensorflow_object_detection/run_me.py).

  El entorno utilizado de la versión 23.3.1 de Anaconda en el que se obtuvieron estos resultados tenía la siguiente configuración:

  | Versión de python | Versión de tensorflow | 
  | :----------------:| :--------------------:| 
  |       3.11        |          2.12         |          

  | Driver version nvidia-smi | Versión de CUDA |  Versión de cudnn   | Versión de cudatoolkit |  Versión de opencv-python |
  |:-------------------------:| :--------------:|:-------------------:| :---------------------:| :------------------------:|
  |     510.108.03            |       11.6      |       8.1           |          11.8          |            4.7.0          |

  Para crear este entorno se siguiero los siguientes pasos:

  ```
  conda create -n nombre_del_entorno python==3.11
  conda activate nombre_del_entorno
  ```
  ```
  conda install cudatoolkit=11.8 cudnn=8.1 -c=conda-forge
  ```
  ```
  pip install tensorflow==2.11
  ```
  ```
  pip install opencv-python
  ```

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

## Semana 17 (10/04/2023-16/04/2023)
* ### Detección de objetos en webcam con TensorFlow con modelos no pre-entrenados

  Para poder detectar, en nuestro caso fresas, es necesario utilizar un modelo entrenado por nosotros. Se utilizó como guía el vídeo [Real Time Sign Language Detection with Tensorflow Object Detection and Python | Deep Learning SSD](https://www.youtube.com/watch?v=pDXdlXlaCco) con repositorio [Real Time Object Detection](https://github.com/nicknochnack/RealTimeObjectDetection).

## Semana 18 (17/04/2023-23/04/2023)
* ### Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados
  El entorno *real_object_detection* creado para esto tenía las siguientes características:

  | Versión de python | Versión de tensorflow | 
  | :----------------:| :--------------------:| 
  |       3.8.16      |          2.11         |          

  | Driver version nvidia-smi | Versión de CUDA |  Versión de cudnn   | Versión de cudatoolkit |  Versión de opencv-python |
  |:-------------------------:| :--------------:|:-------------------:| :---------------------:| :------------------------:|
  |     510.108.03            |       11.6      |       8.1           |          11.2.2        |            4.7.0          |

  Después de crear y activar el entorno de anaconda, e instalar el paquete pandas, se ha tenido que instalar el Object Detection API de tensorflow junto con [Jupyter Notebook](https://jupyter.org).
  ```
  conda install pandas
  ```
  ```
  pip install tensorflow-object-detection-api
  ```
  ```
  conda install jupyter notebook
  ```
  Una vez habiendo accedido a Jupyter Notebook a través del comando `jupyter notebook`, y habiendo empezado a ejecutar bloque a bloque el archivo Tutorial.ipynb, en el bloque **5. Update Config For Transfer Learning** aparece el siguiente error:

  ![Jupyter Notebook module tensorflow has no attribute gfile.png](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Jupyter%20Notebook%20module%20tensorflow%20has%20no%20attribute%20gfile.png)
  
  Se solucionó este problema cambiando en el archivo **config_util.py** del entorno de anaconda, el paquete `tf.gfile`, dado que en TensorFlow 2.0 este paquete se ha reemplazado por `tf.io.gfile`, por lo que al sustituirlo se solventó.

  Sin embargo, surgieron otros problemas:

  ![Parse Error 1](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/ParseError%201.png)
  ![Parse Error 2](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/ParseError%202.png)
  ![Parse Error 3](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/ParseError%203.png)
  ![Parse Error 4](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/ParseError%204.png)
  ![Parse Error 5](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/ParseError%205.png)

  Finalmente, eliminando la línea 172 `fine_tune_checkpoint_version` del archivo [pipeline.config](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/src/strawberry%20detection%20TF/RealTimeObjectDetection/Tensorflow/worspace/models/my_ssd_mobnet/pipeline.config) se terminó solucionando, por lo que pudimos terminar de ejecutar el bloque __5.Update Config For Transfer Learning__ tras cambiar el `pipeline_config.model.ssd.num_classes` en la penúltima celda del bloque 5, a una única clase, para poder obtener en el bloque __6.Train the model__ el comando que tendremos que copiar en la terminal para entrenar nuestro modelo.

  ![AttributeError module numpy has no attribute typeDict](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/AttributeError%20module%20numpy%20has%20no%20attribute%20typeDict.png)

  Instalamos numpy: 
  ```
  pip install numpy==1.21
  ```

  Y volvemos a obtener un error:

  ![ImportError](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/ImportError:%20cannot%20import%20name%20model_lib_v2%20from%20object_detection.png) 

  Para solucionar esto, se tuvo que exportar la ruta a models/research y posteriormente volver a ejecutar el comando obtenido del bloque 6 del programa de jupyter notebook para poder empezar el entrenamiento del modelo.

  ![export PYTHONPATH](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/export%20pythonpath%20models%20research.png) 

  Posiblemente, al haber borrado la `fine_tune_checkpoint_version` del archivo [pipeline.config](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/src/strawberry%20detection%20TF/RealTimeObjectDetection/Tensorflow/worspace/models/my_ssd_mobnet/pipeline.config) nos aparezca un ValueError al intentar ejecutar el comando, por lo que habrá que volver a poner en el archivo [pipeline.config](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/src/strawberry%20detection%20TF/RealTimeObjectDetection/Tensorflow/worspace/models/my_ssd_mobnet/pipeline.config) esta línea para solventarlo.

  ![ValueError Chackpoint version should be V2](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/ValueError%20Checkpoint%20version%20should%20be%20V2.png)
  ![pipeline fine tune checkpoint version V2](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/pipeline%20fine%20tune%20checkpoint%20version%20V2.png)
  
  Finalmente, dejamos entrenando el modelo hasta el paso número 10000 que hemos establecido.

  ![step 100](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/tensorflow%20step%20100.png)
  ![step 10000](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/tensorflow%20step%2010000.png)

## SEMANA 19 (24/04/2023-30/04/2023)
* ### Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados
  Al ejecutar el bloque __7. Load Train Model From Checkpoint__ obtenemos el siguiente problema:

  ![AttributeError](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/AttributeError%20module%20tensorflow%20has%20no%20attribute%20contrib.png)

  Dado que el módulo `tf.contrib` se eliminó en TensorFlow 2.0 y muchas de sus funciones y herramientas se reorganizaron en otros módulos de TensorFlow o se eliminaron por completo, se procedió a buscar qué módulo sustituye las funcionalidades de este para una versión de Tensorflow 2.0 o superior, como lo es en este caso, por lo que se sustituyó en varios archivos de las librerias del entorno el módulo `tf.contrib.slim` por `tf.data`.

  Tras realizar estos cambios, corremos el programa, obteniendo esta vez el siguiente mensaje:

  ![ModuleNotFoundError](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/ModuleNotFoundError%20no%20module%20named%20tensorflowcontrib.png)

  Para solucionarlo, al tener que actualizar el código, dada la versión de Tensorflow utilizada, se cambió la línea `from tensorflow.contrib.image.python.os import image_os` por `import tensorflow.image as image_ops`.
  También se tuvo que cambiar en la línea 27 del archivo nasnet.py  situado en la ruta /anaconda3/envs/real_object_detection/lib/python3.8/site-packages/object_detection-0.1-py3.8.egg/nets/nasnet/nasnet.py , la instrucción `from tensorflow.contrib import training as contrib_training` por: 
  ```
  import tensorflow as tf
  from tensorflow.keras import callbacks, optimizers
  ```
  Otro de los errores que se han obtenido debido a esta incompatibilidad con las versiones más recientes de Tensorflow ha sido: 
  ![AttributeError](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/bugs/AttributeError%20module%20tensorflow%20has%20no%20attribute%20contrib%20arg_scope.png)

  Dado que del bloque número 7 del archivo [Tutorial_actualizado](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/src/strawberry%20detection%20TF/RealTimeObjectDetection/Tutorial_actualizado.ipynb) únicamente se utilizaría en caso de querer cargar un modelo de entrenamiento desde su último checkpoint, volveremos más adelante para terminar de actualizar todos los archivos que contengan módulos, funciones y herramientas relativas a TF 1, que actualmente se hayan reorganizado en otros módulos en TF 2.

  Al ejecutar el bloque siguiente ( __8. Detect in Real Time__), obtenemos el siguiente mensaje de error:

  ![Name Error](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/NameError%20name%20label_map_util%20is%20not%20defined.png)

  Por lo que en la celda en la que se realizan las importaciones, habrá que incluir `from object_detection.utils import label_map_util` para solucionarlo.
  
  También es posible que, si no tenemos la variable _cap_, a través de la cuál vamos a capturar el vídeo de nuestra cámara, definida previamente, exista un error proveniente de la celda en la que se ejecuta la instrucción `cap.release()` del tipo:

  ![Name Error](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/NameError%20name%20cap%20is%20not%20defined.png) 

  Por lo que se solucionará borrando esa celda o no ejecutándola.

  Al ejecutar el siguiente bloque obtenemos también el siguiente error del tipo __NameError__:
  ![Name Error](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/NameError%20name%20tf%20is%20not%20defined.png)

  Por lo que importamos tensorflow como tf en el bloque previo.
  ```
  import tensorflow as tf
  ```
  Tras solucionar esto e intentar ejecutar de nuevo el bloque, se obtiene otro error similar:
  ![Name Error](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/NameError%20name%20detect_fn%20is%20not%20defined.png)

  Paralelamente, se decició ralizar un tutorial sobre cómo funcionaba Jupyter Notebook dado que nunca antes había trabajado con esta herramienta. Para ello, se revisó la documentación de la página oficial de [Jupyter Notebook](https://docs.jupyter.org/en/latest/install.html) y se realizaró un [tutorial para principiantes de Jupyter Notebook con python](https://www.youtube.com/watch?v=2WL-XTl2QYI), siendo como resultado de esto el archivo [Python Starter](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/strawberry%20detection%20TF/RealTimeObjectDetection/JN%20Starter%20Folder/Python%20Starter.ipynb).
