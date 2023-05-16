![Progreso mayo 2023](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/portadas/Portada%20Mayo%202023.png)

__[SEMANA 20 (01/05/2023-07/05/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#semana-20-01052023-07052023)__
* [Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023/_edit#detecci%C3%B3n-de-objetos-en-webcam-con-tensorflow-con-modelos-no-pre-entrenados)

  - [Detección de una única fresa con luz natural y de día](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-una-%C3%BAnica-fresa-con-luz-natural-de-d%C3%ADa)

  - [Detección de varias fresas con luz natural y de día](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-varias-fresas-con-luz-natural-de-d%C3%ADa)

  - [Detección de varias fresas en un mismo recipiente con luz natural y de día](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-varias-fresas-en-un-mismo-recipiente-con-luz-natural-de-d%C3%ADa)

__[SEMANA 21 (08/05/2023-14/05/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#semana-21-08052023-14052023)__
* [Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-fresas-en-webcam-con-tensorflow-con-modelos-no-pre-entrenados-1)

  - [Detección de una única fresa con luz artificial y de día](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-varias-fresas-con-luz-artifical-de-d%C3%ADa)

  - [Detección de varias fresas con luz artificial y de día](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-varias-fresas-con-luz-artificial-de-d%C3%ADa)

  - [Detección de varias fresas en un mismo recipiente con luz artificial y de día](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-varias-fresas-en-un-mismo-recipiente-con-luz-artificial-de-d%C3%ADa)

__[SEMANA 22 (15/05/2023-21/05/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#semana-22-15052023-21052023)__

* [Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-fresas-en-webcam-con-tensorflow-con-modelos-no-pre-entrenados-2)

  - [Detección de una única fresa con luz artificial y de noche](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-varias-fresas-con-luz-artificial-de-noche)

  - [Detección de varias fresas con luz artificial y de noche](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-varias-fresas-con-luz-artificial-de-noche-1)

  - [Detección de varias fresas en un mismo recipiente con luz artificial y de noche](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#detecci%C3%B3n-de-varias-fresas-en-un-mismo-recipiente-con-luz-artificial-de-noche)

* [Conclusiones](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#conclusiones)

## Semana 20 (01/05/2023-07/05/2023)
* ### Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados
  Finalmente el error _Name Error: name 'detect_fn' is not defined_ , venía dado por no haber podido ejecutar la celda del bloque anterior en la que se definía la funciión __detect_fn(image)__, por lo que tras cambiar varias líneas de diferentes archivos, se llegó al siguiente mensaje:

  ![Unexpected exception](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/bugs/Unexpected%20exception%20formatting%20exception.png)

  Para solucionar esto, se sustituyó en el archivo __ssd_mobilenet_V2_fpn_feature_extractor.py__ la forma de llamar a la función `conv2d` por `tf.keras.layers.Conv2D`.

  Tras este cambio se consiguió ejecutar el programa, tal y como se muestra en la siguiente captura de pantalla, por lo que se procedió a llevar a cabo diferentes pruebas de detección al respecto.

  ![Deteccion fresas JN](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20fresas%20JN.png)

  Al reiniciar el equipo, o tener que reiniciar el kernel, posiblemente pueda aparecer el siguiente error al intentar ejecutar de nuevo el archivo:

  ![Value Error](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/bugs/ValueError%20Unknown%20ssd%20feature%20extractor.png)

  Por lo que habrá que ejecutar en la terminal el siguiente comando para que Python pueda encontrar el módulo cuando se importe en un script, antes de volver a abrir jupyter notebook:

  ```
  export PYTHONPATH=$PYTHONPATH:/home/dcampoamor/anaconda3/envs/real_object_detection/lib/python3.8/site-packages/object_detection-0.1-py3.8.egg
  jupyter notebook
  ```
  
  * #### Detección de una única fresa con luz natural de día: 

    Se puede ver las pruebas en lo que respecta a este apartado en el [Vídeo de la detección de una fresa con luz natural de día.](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20una%20fresa%20luz%20natural%20dia%20JN.mp4)
    ![Una fresa luz natural dia](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20una%20fresa%20luz%20natural%20dia%20JN.png)

  * #### Detección de varias fresas con luz natural de día: 
  
    Se puede ver las pruebas en lo que respecta a este apartado en [Vídeo de la detección de dos fresas con luz natural y de día](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20dos%20fresas%20luz%20natural%20dia%20JN.mp4) y en el [Vídeo de la detección de varias fresas con luz natural y de día.](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20varias%20fresas%20luz%20natural%20dia%20JN.mp4)
    ![Dos fresas luz natural dia](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20dos%20fresas%20luz%20natural%20dia%20JN.png)

    ![Varias fresas luz natural dia](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20varias%20fresas%20luz%20natural%20dia%20JN.png)

   * #### Detección de varias fresas en un mismo recipiente con luz natural de día: 

     Se puede ver las pruebas en lo que respecta a este apartado en los [Vídeo 1 de la detección de varias fresas en un recipiente con luz natural y de día](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%201%20deteccion%20varias%20fresas%20en%20recipiente%20luz%20natural%20dia%20JN.mp4) y en el [Vídeo 2 de la detección de varias fresas en un recipiente con luz natural y de día.](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%202%20deteccion%20varias%20fresas%20recipiente%20luz%20natural%20dia%20JN.mp4)
     ![Varias fresas recipiente luz natural dia](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20varias%20fresas%20en%20recipiente%20luz%20natural%20dia%20JN.png)

## Semana 21 (08/05/2023-14/05/2023)
* ### Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados

  * #### Detección de una única fresa con luz artifical de día: 

    Se puede ver las pruebas en lo que respecta a este apartado en el [Vídeo de la detección de una fresa con luz artificial de día.](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20una%20fresa%20luz%20artificial%20dia%20JN.mp4)
    ![Una fresa luz artificial dia](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20una%20fresa%20luz%20artificial%20dia%20JN.png)

  * #### Detección de varias fresas con luz artificial de día:
    
    Se puede ver las pruebas en lo que respecta a este apartado en [Vídeo de la detección de dos fresas con luz artificial y de día](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20dos%20fresas%20luz%20artificial%20dia%20JN.mp4) y en [Vídeo de la detección de varias fresas con luz artificial y de día.](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20varias%20fresas%20luz%20artificial%20dia%20JN.mp4)

    ![Dos fresas luz artificial dia ](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20dos%20fresas%20luz%20artificial%20dia%20JN.png)

    ![Varias fresas luz artificial dia ](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20varias%20fresas%20luz%20artificial%20dia%20JN.png)

  * #### Detección de varias fresas en un mismo recipiente con luz artificial de día: 

    Se puede ver las pruebas en lo que respecta a este apartado en el [Vídeo de la detección de varias fresas en un recipiente con luz artificial y de día.](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20varias%20fresas%20en%20recipiente%20luz%20artificial%20dia%20JN.mp4)

    ![Varias fresas recipiente luz artificial dia](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20varias%20fresas%20en%20recipiente%20luz%20artificial%20dia%20JN.png)
  

## Semana 22 (15/05/2023-21/05/2023)
* ### Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados

  * #### Detección de una única fresa con luz artificial de noche: 

    Se puede ver las pruebas en lo que respecta a este apartado en el [Vídeo de la detección de una fresa con luz artificial de noche.](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20una%20fresa%20luz%20artificial%20de%20noche%20JN.mp4)
    
    ![Una fresa luz artificial noche](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20una%20fresa%20luz%20artificial%20de%20noche%20JN.png)

  * #### Detección de varias fresas con luz artificial de noche:

    Se puede ver las pruebas en lo que respecta a este apartado en [Vídeo de la detección de dos fresas con luz atificial y de noche](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20dos%20fresas%20luz%20artificial%20de%20noche%20JN.mp4) y en [Vídeo de la detección de varias fresas con luz artificial y de noche.](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20varias%20fresas%20en%20recipiente%20luz%20artificial%20de%20noche%20JN.mp4)

    ![Dos fresas luz artificial noche](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20dos%20fresas%20luz%20artificial%20de%20noche%20JN.png)

    ![Varias fresas luz artificial noche](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20varias%20fresas%20luz%20artificial%20de%20noche%20JN.png)

  * #### Detección de varias fresas en un mismo recipiente con luz artificial de noche:

    Se puede ver las pruebas en lo que respecta a este apartado en el [Vídeo de la detección de varias fresas en un recipiente con luz artificial y de noche.](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Video%20deteccion%20varias%20fresas%20en%20recipiente%20luz%20artificial%20de%20noche%20JN.mp4)

    ![Varias fresas recipiente luz artificial noche](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/code/tensorflow/Deteccion%20fresas%20JN/Deteccion%20varias%20fresas%20en%20recipiente%20luz%20artificial%20de%20noche%20JN.png)

* ### Conclusiones
