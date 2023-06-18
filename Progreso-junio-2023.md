![Progreso junio 2023](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/portadas/Portada%20Junio%202023.jpeg)

__[SEMANA 24 (29/05/2023-04/06/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-junio-2023#semana-24-29052023-04062023)__
* [Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados (faster rcnn resnet101 v1 640x640)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-fresas-en-webcam-con-tensorflow-con-modelos-no-pre-entrenados-faster-rcnn-resnet101-v1-1024x1024)

__[SEMANA 25 (12/06/2023-18/06/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-junio-2023#semana-25--29062023-04062023)__
* [Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados (faster rcnn resnet101 v1 640x640)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-junio-2023#detecci%C3%B3n-de-fresas-en-webcam-con-tensorflow-con-modelos-no-pre-entrenados-faster-rcnn-resnet101-v1-640x640-1)

* [Elabración de la memoria]( https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-junio-2023#elaboraci%C3%B3n-de-la-memoria)

## Semana 24 (29/05/2023-04/06/2023)
* ### Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados (faster rcnn resnet101 v1 640x640)

  Se intentó entrenar otro modelo diferente con el algoritmo, siguiendo los mismos pasos que anteriormente, obteniendo los siguientes problemas:

  ![Import Error](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/ImportError%20cannot%20import%20name%20string_int_label_map_pb2%20from%20object_detection%20protos.png)

  Para solucionar esto, se ejecutó el comando `protoc object_detection/protos/*.proto --python_out=.` en la ubicación _/RealTimeObjectDetection/Tensorflow/models/research/object_detection_ y posteriormente, introducir el programa [string_int_label_map_pb2.py]() en el archivo __protos__ con la ubicación _/home/dcampoamor/RealTimeObjectDetection/Tensorflow/models/research/object_detection/protos._

  El siguiente problema que se encontró al solucionar esto fue el siguiente:

  ![Assertion Error](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/Assertion%20Error%20Found%20520%20Python%20objects%20that%20were%20not%20bound%20to%20checkpoint%20values.png)

  Se cambió en el archivo [pipeline.congif](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/strawberry%20detection%20TF/RealTimeObjectDetection/Tensorflow/worspace/models/my_faster_rcnn_resnet101/pipeline.config) la siguiente línea:
  ```
  fine_tune_checkpoint_type: "classification"
  ```
  Por:
  ```
  fine_tune_checkpoint_type: "detection"
  ```
  ![pipeline faster rcnn resnet](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Comprobacion%20luz%20my_faster_rcnn_resnet101/pipeline_config%20faster%20rcnn%20resnet%20101.png)

  Y para solventar el problema del exceso del 10% de la memoria libre del sistema al llevar a cabo este cambio y volver a ejecutar el comando para entrenar el modelo, se cambió en el mismo archivo [pipeline.config](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/strawberry%20detection%20TF/RealTimeObjectDetection/Tensorflow/worspace/models/my_faster_rcnn_resnet101/pipeline.config) el tamaño del __batch_size__ de 4 a 2. 

  Al continuar ejecutando el cuaderno de Jupyter [Ripe strawberries detection my_faster_rcnn_resnet101](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/src/strawberry%20detection%20TF/RealTimeObjectDetection/Ripe%20strawberries%20detection%20my_faster_rcnn_resnet101.ipynb) en el bloque __8. Detect in Real-Time__ se encuentra el siguiente error:

  ![Name Error image](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/NameError%20image%20is%20not%20defined.png)

  Debido a una copia previa al archivo definitivo de [Ripe strawberries detection my_ssd_mobnet.ipynb](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/src/strawberry%20detection%20TF/RealTimeObjectDetection/Ripe%20strawberry%20detection%20my_ssd_mobnet.ipynb), existían cambios que no se habían aplicado en el archivo [Ripe strawberries detection my_faster_rcnn_resnet101.ipynb](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/src/strawberry%20detection%20TF/RealTimeObjectDetection/Ripe%20strawberries%20detection%20my_faster_rcnn_resnet101.ipynb)

## Semana 25  (12/06/2023-18/06/2023)
* ### Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados (faster rcnn resnet101 v1 640x640)

  Tras el entrenamiento de un segundo modelo (faster_rcnn_resnet101_v1_640x640) para poder comprobar como variaba la detección de las fresas según el modelo que se utiliza, a la hora de ejecutar el programa, se detecta que los FPS con este modelo son muy bajos, siendo poco fluida la detección como se puede observar en el [Video primera ejecucion my_faster_rcnn_resnet101.](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Comprobacion%20luz%20my_faster_rcnn_resnet101/Video%20primera%20ejecucion%20my_faster_rcnn_resnet101.mp4)

  ![star](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Comprobacion%20luz%20my_faster_rcnn_resnet101/starting%20faster%20rcnn%20resnet101%20training.png)

  ![end of training](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Comprobacion%20luz%20my_faster_rcnn_resnet101/faster%20rcnn%20resnet101%20training.png)

  Además, en este vídeo, se puede observar que pese a haber cambiado únicamente el modelo para el entrenamiento, no se realizan recuadros sobre la fresa, siendo un problema esto, por lo que se revisará el archivo [pipeline.config](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/src/strawberry%20detection%20TF/RealTimeObjectDetection/Tensorflow/worspace/models/my_faster_rcnn_resnet101/pipeline.config) por si hubiera podido pasar por algún dato que no estuviese puesto como debería.

  Se volvió a entrenar desde cero el modelo, para ver si algún proceso a seguir según el cuaderno de jupyter se pudiera haber hecho mal, provocando que no se detectasen las fresas posteriormente, pero se obtuvo el mismo resultado negativo que el explicado anteriormente.

* ### Elaboración de la memoria

  De manera paralela a la consecución de pruebas, se inició la elaboración de la [memoria](https://github.com/dcampoamor/tfg-dcampoamor/tree/dcampoamor_main/memoria) del trabajo. 
    
  