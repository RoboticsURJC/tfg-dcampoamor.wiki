![Progreso mayo 2023](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/portadas/Portada%20Mayo%202023.png)

__[SEMANA 20 (01/05/2023-07/05/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023#semana-20-01052023-07052023)__
* [Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2023/_edit#detecci%C3%B3n-de-objetos-en-webcam-con-tensorflow-con-modelos-no-pre-entrenados)

## Semana 20 (01/05/2023-07/05/2023)
* ### Detección de fresas en webcam con TensorFlow con modelos no pre-entrenados
  Finalmente el error _Name Error: name 'detect_fn' is not defined_ , venía dado por no haber podido ejecutar la celda del bloque anterior en la que se definía la funciión __detect_fn(image)__, por lo que tras cambiar varias líneas de diferentes archivos, se llegó al siguiente mensaje:

  ![Unexpected exception](https://github.com/dcampoamor/tfg-dcampoamor/blob/main/img/bugs/Unexpected%20exception%20formatting%20exception.png)

  Para solucionar esto, se sustituyó en el archivo __ssd_mobilenet_V2_fpn_feature_extractor.py__ la forma de llamar a la función `conv2d` por `tf.keras.layers.Conv2D`.

  Tras este cambio se consiguió ejecutar el programa, tal y como se muestra en la siguiente captura de pantalla, por lo que se procedió a llevar a cabo diferentes pruebas de detección al respecto.