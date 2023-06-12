![Progreso mayo 2023](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/portadas/Portada%20Mayo%202023.png)

__[SEMANA 20 (01/05/2023-07/05/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#semana-20-01052023-07052023)__
* [Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados (ssd mobilenet v2 320x320)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023/_edit#detecci%C3%B3n-de-objetos-en-webcam-con-tensorflow-con-modelos-no-pre-entrenados)

  - [Detección de una única fresa con luz natural y de día](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-una-%C3%BAnica-fresa-con-luz-natural-de-d%C3%ADa)

  - [Detección de varias fresas con luz natural y de día](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-varias-fresas-con-luz-natural-de-d%C3%ADa)

  - [Detección de varias fresas en un mismo recipiente con luz natural y de día](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-varias-fresas-en-un-mismo-recipiente-con-luz-natural-de-d%C3%ADa)

__[SEMANA 21 (08/05/2023-14/05/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#semana-21-08052023-14052023)__
* [Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados (ssd mobilenet v2 320x320)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-fresas-en-webcam-con-tensorflow-con-modelos-no-pre-entrenados-1)

  - [Detección de una única fresa con luz artificial y de día](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-varias-fresas-con-luz-artifical-de-d%C3%ADa)

  - [Detección de varias fresas con luz artificial y de día](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-varias-fresas-con-luz-artificial-de-d%C3%ADa)

  - [Detección de varias fresas en un mismo recipiente con luz artificial y de día](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-varias-fresas-en-un-mismo-recipiente-con-luz-artificial-de-d%C3%ADa)

__[SEMANA 22 (15/05/2023-21/05/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#semana-22-15052023-21052023)__

* [Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados (ssd mobilenet v2 320x320)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-fresas-en-webcam-con-tensorflow-con-modelos-no-pre-entrenados-2)

  - [Detección de una única fresa con luz artificial y de noche](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-varias-fresas-con-luz-artificial-de-noche)

  - [Detección de varias fresas con luz artificial y de noche](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-varias-fresas-con-luz-artificial-de-noche-1)

  - [Detección de varias fresas en un mismo recipiente con luz artificial y de noche](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-varias-fresas-en-un-mismo-recipiente-con-luz-artificial-de-noche)

__[SEMANA 23 (22/05/2023-28/05/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#semana-23-22052023-28052023)__

* [Conclusiones](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#conclusiones)

__[SEMANA 24 (29/05/2023-04/06/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#semana-24-29032023-04062023)__
* [Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados (faster rcnn resnet101 v1 1024x1024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-fresas-en-webcam-con-tensorflow-con-modelos-no-pre-entrenados-faster-rcnn-resnet101-v1-1024x1024)

## Semana 20 (01/05/2023-07/05/2023)
* ### Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados (ssd mobilenet v2 320x320)
  Finalmente el error _Name Error: name 'detect_fn' is not defined_ , venía dado por no haber podido ejecutar la celda del bloque anterior en la que se definía la funciión __detect_fn(image)__, por lo que tras cambiar varias líneas de diferentes archivos, se llegó al siguiente mensaje:

  ![Unexpected exception](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/Unexpected%20exception%20formatting%20exception.png)

  Para solucionar esto, se sustituyó en el archivo __ssd_mobilenet_V2_fpn_feature_extractor.py__ la forma de llamar a la función `conv2d` por `tf.keras.layers.Conv2D`.

  Tras este cambio se consiguió ejecutar el programa, tal y como se muestra en la siguiente captura de pantalla, por lo que se procedió a llevar a cabo diferentes pruebas de detección al respecto.

  ![Deteccion fresas JN](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20fresas%20JN.png)

  Al reiniciar el equipo, o tener que reiniciar el kernel, posiblemente pueda aparecer el siguiente error al intentar ejecutar de nuevo el archivo:

  ![Value Error](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/ValueError%20Unknown%20ssd%20feature%20extractor.png)

  Por lo que habrá que ejecutar en la terminal el siguiente comando para que Python pueda encontrar el módulo cuando se importe en un script, antes de volver a abrir jupyter notebook:

  ```
  export PYTHONPATH=$PYTHONPATH:/home/dcampoamor/anaconda3/envs/real_object_detection/lib/python3.8/site-packages/object_detection-0.1-py3.8.egg
  jupyter notebook
  ```
  
  * #### Detección de una única fresa con luz natural de día: 

    Se puede ver las pruebas en lo que respecta a este apartado en el [Vídeo de la detección de una fresa con luz natural de día.](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20una%20fresa%20luz%20natural%20dia%20JN.mp4)

    ![Una fresa luz natural dia](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20una%20fresa%20luz%20natural%20dia%20JN.png)

  * #### Detección de varias fresas con luz natural de día: 
  
    Se puede ver las pruebas en lo que respecta a este apartado en [Vídeo de la detección de dos fresas con luz natural y de día](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20dos%20fresas%20luz%20natural%20dia%20JN.mp4) y en el [Vídeo de la detección de varias fresas con luz natural y de día.](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20varias%20fresas%20luz%20natural%20dia%20JN.mp4)

    ![Dos fresas luz natural dia](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20dos%20fresas%20luz%20natural%20dia%20JN.png)

    ![Varias fresas luz natural dia](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20varias%20fresas%20luz%20natural%20dia%20JN.png)

   * #### Detección de varias fresas en un mismo recipiente con luz natural de día: 

     Se puede ver las pruebas en lo que respecta a este apartado en los [Vídeo 1 de la detección de varias fresas en un recipiente con luz natural y de día](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%201%20deteccion%20varias%20fresas%20en%20recipiente%20luz%20natural%20dia%20JN.mp4) y en el [Vídeo 2 de la detección de varias fresas en un recipiente con luz natural y de día.](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%202%20deteccion%20varias%20fresas%20recipiente%20luz%20natural%20dia%20JN.mp4)
     ![Varias fresas recipiente luz natural dia](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/dcampoamor_img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20varias%20fresas%20en%20recipiente%20luz%20natural%20dia%20JN.png)

## Semana 21 (08/05/2023-14/05/2023)
* ### Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados (ssd mobilenet v2 320x320)

  * #### Detección de una única fresa con luz artifical de día: 

    Se puede ver las pruebas en lo que respecta a este apartado en el [Vídeo de la detección de una fresa con luz artificial de día.](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20una%20fresa%20luz%20artificial%20dia%20JN.mp4)

    ![Una fresa luz artificial dia](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20una%20fresa%20luz%20artificial%20dia%20JN.png)

  * #### Detección de varias fresas con luz artificial de día:
    
    Se puede ver las pruebas en lo que respecta a este apartado en [Vídeo de la detección de dos fresas con luz artificial y de día](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20dos%20fresas%20luz%20artificial%20dia%20JN.mp4) y en [Vídeo de la detección de varias fresas con luz artificial y de día.](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20varias%20fresas%20luz%20artificial%20dia%20JN.mp4)

    ![Dos fresas luz artificial dia ](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20dos%20fresas%20luz%20artificial%20dia%20JN.png)

    ![Varias fresas luz artificial dia ](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20varias%20fresas%20luz%20artificial%20dia%20JN.png)

  * #### Detección de varias fresas en un mismo recipiente con luz artificial de día: 

    Se puede ver las pruebas en lo que respecta a este apartado en el [Vídeo de la detección de varias fresas en un recipiente con luz artificial y de día.](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20varias%20fresas%20en%20recipiente%20luz%20artificial%20dia%20JN.mp4)

    ![Varias fresas recipiente luz artificial dia](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20varias%20fresas%20en%20recipiente%20luz%20artificial%20dia%20JN.png)
  

## Semana 22 (15/05/2023-21/05/2023)
* ### Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados (ssd mobilenet v2 320x320)

  * #### Detección de una única fresa con luz artificial de noche: 

    Se puede ver las pruebas en lo que respecta a este apartado en el [Vídeo de la detección de una fresa con luz artificial de noche.](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20una%20fresa%20luz%20artificial%20de%20noche%20JN.mp4)
    
    ![Una fresa luz artificial noche](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20una%20fresa%20luz%20artificial%20de%20noche%20JN.png)

  * #### Detección de varias fresas con luz artificial de noche:

    Se puede ver las pruebas en lo que respecta a este apartado en [Vídeo de la detección de dos fresas con luz atificial y de noche](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20dos%20fresas%20luz%20artificial%20de%20noche%20JN.mp4) y en [Vídeo de la detección de varias fresas con luz artificial y de noche.](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20varias%20fresas%20en%20recipiente%20luz%20artificial%20de%20noche%20JN.mp4)

    ![Dos fresas luz artificial noche](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20dos%20fresas%20luz%20artificial%20de%20noche%20JN.png)

    ![Varias fresas luz artificial noche](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20varias%20fresas%20luz%20artificial%20de%20noche%20JN.png)

  * #### Detección de varias fresas en un mismo recipiente con luz artificial de noche:

    Se puede ver las pruebas en lo que respecta a este apartado en el [Vídeo de la detección de varias fresas en un recipiente con luz artificial y de noche.](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20varias%20fresas%20en%20recipiente%20luz%20artificial%20de%20noche%20JN.mp4)

    ![Varias fresas recipiente luz artificial noche](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20varias%20fresas%20en%20recipiente%20luz%20artificial%20de%20noche%20JN.png)

  Después de llevar a cabo estas pruebas, se pasó a introducir en el programa de detección varios añadidos para obtener más datos sobre estas detecciones y poder mejorar el programa. Entre estos nuevos cambios se encuentran la instrucción `cv2.destroyAllWindows()`, dado que antes de introducir este comando, al pulsar la letra 'q' se dejaba de captar lo que se podía ver por la cámara del ordenador, pero no se cerraba la ventana emergente 'object detection', a la que también se le cambió el nombre por 'strawberry detection', teniendo que que forzar su cierre, por lo que si posteriormente se quería volver a ejecutar el programa para realizar una nueva detección, aparecía el siguiente mensaje de error, por lo que había que volver a ejecutar todo el programa desde el inicio, de nuevo.  

  ![Kernel Restarting](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/Kernel%20Restarting.png)
  ![Dead kernel](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/Dead%20Kernel.png)
  
  También se introdujo en el código, el cálculo de los FPS (frame per second), es decir, la medida de la frecuencia de cuadros en el vídeo, ya que representa la cantidad de imágenes individuales que se muestran en un segundo, midiendo la velocidad de procesamiento de los cuadros. Este dato será útil para comparar entre el uso de varios modelos para la detección, ya que un FPS más alto indica que se están procesando más cuadros por segundo, lo que generalmente se considera deseable para aplicaciones en tiempo real.

  ```
  # Setup Time
  startTime = 0
  currentTime = time.time()
  fps = 1/(currentTime - startTime)
  startTime = currentTime
  ```
  Y finalmente para mostrarlo en la ventana emergente durante la captura de vídeo de la webcam ` cv2.putText(image_np_with_detections, "FPS: " + str(int(fps)), (40, 40), cv2.FONT_HERSHEY_PLAIN,1, (0,255,0),2)` donde:
  
  * **'image_np_with_detections':** Es la imagen en la cual se escribirá el texto.

  * **"FPS: " + str(int(fps))**: Es el texto que se mostrará en la imagen. En este caso, se mostrará el valor de FPS (cuadros por segundo) como una cadena de texto.

  * **'(40, 40)'**: Son las coordenadas (x, y) del punto de inicio del texto en la imagen.

  * **'cv2.FONT_HERSHEY_PLAIN'**: Es el estilo de fuente que se utilizará para el texto.

  * **'1'**: Es el tamaño de la fuente.
 
  * **'(0, 255, 0)'**: Es el color del texto en formato BGR (azul, verde, rojo). En este caso, el color es verde.

  * **'2'**: Es el grosor del contorno del texto.

  A parte de esto, también se quiso encontrar el punto medio del recuadro de la primera detección, por lo que se utilizó el siguiente fragmento de código para el cálculo de las coordenadas centrales de esta primera detección:

  ```
  detection_boxes = detections['detection_boxes'][0]
  ymin, xmin, ymax, xmax = detection_boxes

  # Cálculo de las coordenadas centrales
  x_center = int((xmin + xmax) * image_np.shape[1] / 2)
  y_center = int((ymin + ymax) * image_np.shape[0] / 2)

  print("Coordenadas centrales de la detección:")
  print("x_center:", x_center)
  print("y_center:", y_center)
  ```
  Para poder limpiar el resultado de las celdas de salida, y que no se acumulasen las coordenadas de diferentes intentos de detección, se añadieron las líneas `from IPython.display import clear_output` en la primera celda del bloque **8.Detect in Real-Time** y tras cerrar la ventana emergente después de detener la visualización a través de la cámara, el comando `clear_output()`, obteniendo como resultado lo siguiente:

  ![Coordenadas centrales bbox](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Coordenadas%20centrales%20deteccion%20JN.png)

  Todos estos cambios se encuentran en el archivo [Ripe strawberry detection](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/src/strawberry%20detection%20TF/RealTimeObjectDetection/Ripe%20strawberry%20detection%20.ipynb), dado que el modelo de momento únicamente reconoce fresas maduras. 

  Para comprobar la aparente mejora del porcentaje de la detección con luz artificial frente a luz natural, se realizaron capturas de pantalla durante la ejecución del programa a lo largo del día, pudiendo diferenciar en la ejecución del mismo horas con alta luminosidad y con baja luminosidad, y definidas estas de la siguiente manera: 

  | Alta luminosidad | Baja luminosidad |
  |:----------------:|:----------------:|
  | 9:00 h - 19:00 h |19:30 h - 21:30 h |

  La bombilla utilizada para estas pruebas es una bombilla halógena de 12V y 20W. 
  
  Las imágenes obtenidas se encuentran en la carpeta [Comprobación de luz con el modelo my_ssd_mobnet.](https://github.com/RoboticsURJC/tfg-dcampoamor/tree/main/img/code/tensorflow/Comprobacion%20luz%20my_ssd_mobnet)
  

## Semana 23 (22/05/2023-28/05/2023)
* ### Conclusiones

  De la recopilación de imágenes obtenidas de la ejecución del programa a lo largo del día, se pudieron obtener los siguientes resultados recogidos en el archivo [Comprobación mejora luz artificial](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/Comprobacion%20luz%20my_ssd_mobnet/Comprobacion%20mejora%20luz%20artificial.ods).

  ![Grafica deteccion alta luminosidad my_ssd_mobnet](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/Comprobacion%20luz%20my_ssd_mobnet/Grafica%20deteccion%20alta%20luminosidad.png)

  ![Grafica deteccion baja luminosidad my_ssd_mobnet](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/Comprobacion%20luz%20my_ssd_mobnet/Grafica%20deteccion%20baja%20luminosidad.png)

  Tal y como era de esperar, el porcentaje de detección con luz natural y alta luminosidad es superior a la detección con luz natural con baja luminosidad, mientras que se puede observar que para ambos casos de luminosidad, la detección utilizando luz artificial mejora el porcentaje de detección de fresas, suponiendo esta utilización un incremento mayor para los casos de baja luminosidad.

  ![Tabla media deteccion alta luminosidad](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Comprobacion%20luz%20my_ssd_mobnet/Tabla%20media%20deteccion%20alta%20luminosidad.png) ![Tabla media deteccion baja luminosidad](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Comprobacion%20luz%20my_ssd_mobnet/Tabla%20media%20deteccion%20baja%20luminosidad.png)

  ![Deteccion media alta luminosidad](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Comprobacion%20luz%20my_ssd_mobnet/Deteccion%20media%20con%20alta%20luminosidad.png)

  ![Deteccion media con baja luminosidad](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/code/tensorflow/Comprobacion%20luz%20my_ssd_mobnet/Deteccion%20media%20con%20baja%20luminosidad.png)

## Semana 24 (29/03/2023-04/06/2023)
* ### Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados (faster rcnn resnet101 v1 1024x1024)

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

  ![starting training](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/Comprobacion%20luz%20my_faster_rcnn_resnet101/starting%20faster%20rcnn%20resnet101%20training.png)

  ![end of training](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/tensorflow/Comprobacion%20luz%20my_faster_rcnn_resnet101/faster%20rcnn%20resnet101%20training.png)

  Al continuar ejecutando el cuaderno de Jupyter [Ripe strawberries detection my_faster_rcnn_resnet101](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/src/strawberry%20detection%20TF/RealTimeObjectDetection/Ripe%20strawberries%20detection%20my_faster_rcnn_resnet101.ipynb) en el bloque __8. Detect in Real-Time__ se encuentra el siguiente error:

  ![Name Error image](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/bugs/NameError%20image%20is%20not%20defined.png)

  Debido a una copia previa al archivo definitivo de [Ripe strawberries detection my_ssd_mobnet.ipynb](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/src/strawberry%20detection%20TF/RealTimeObjectDetection/Ripe%20strawberry%20detection%20my_ssd_mobnet.ipynb), existían cambios que no se habían aplicado en el archivo [Ripe strawberries detection my_faster_rcnn_resnet101.ipynb](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/src/strawberry%20detection%20TF/RealTimeObjectDetection/Ripe%20strawberries%20detection%20my_faster_rcnn_resnet101.ipynb)