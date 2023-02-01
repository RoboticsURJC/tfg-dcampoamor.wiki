![Portada febrero 2023](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Potada%20Febrero%202023.png)

# Índice 

__[SEMANA 10 (1/02/2023-5/02/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/_new#semana-10-1022023-5022023)__

* [Deteccción de objetos con YOLO y TensorFlow](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/_new#detecci%C3%B3n-de-objetos-con-yolo-y-tensorflow)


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


  