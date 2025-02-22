![Progreso enero 2025](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Portada%20Enero%202025.png)

__[SEMANA 74 (13/01/2025-19/01/2025)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2025#semana-74-13012025-19012025)__
* [Pruebas de comunicación y envío de posiciones al robot](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2024#pruebas-de-comunicaci%C3%B3n-y-env%C3%ADo-de-posiciones-al-robot)

* [Elaboración del _Capítulo 4: Plataforma de desarrollo_](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2024#elaboraci%C3%B3n-del-cap%C3%ADtulo-4-plataforma-de-desarrollo)

__[SEMANA 75 (20/01/2025-26/01/2025)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2025#semana-75-20012025-26012025)__
* [Actualización de la Wiki de Github](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2025#actualizaci%C3%B3n-de-la-wiki-de-github)

## SEMANA 74 (13/01/2025-19/01/2025)
* ### Pruebas de comunicación y envío de posiciones al robot
  Se consiguió poder probar por primera vez con el código [xmlrpc_deteccionfresas.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/xmlrpc_deteccionfresas.py) en el que se detectaban las fresas, sus coordenadas y distancia respecto a la cámara, con la cámara destinada a esta aplicación y un robot real, en este caso un UR3e. Para ello, primero se editó el programa del UR, ya que se introdujeron mensajes de depuración y se modificaron los tipos de movimiento dentro del programa, para que, en lugar de utilizar un `MoveP`, que utiliza interpolación polinómica para suavizar las transiciones y está diseñado principalmente para movimientos suaves en trayectorias cartesianas, se utilizase `MoveL`, que realiza un movimiento lineal en el espacio cartesiano, haciendo que el robot siga una línea recta desde la posición inicial hasta la posición objetivo.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Modificaciones%20programa%20UR.jpeg)

  Así mismo, el vídeo [Pruebas con Robot UR y camara final para movimiento de robot.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Pruebas%20con%20Robot%20UR%20y%20camara%20final%20para%20movimiento%20de%20robot.mp4) muestra estas pruebas, en las que, a pesar de obtener unas coordenadas claramente alcanzables a las que llegar por estar dentro del alcance del brazo, el brazo no se mueve en la dirección que debería dentro de su eje de coordenadas.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Problemas%20alcance%20pruebas%20con%20UR3e%20y%20camara.png)
 
  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Pruebas%20UR%20con%20camara%20para%20movimiento%20de%20robot.jpeg)

* ### Elaboración del _Capítulo 4: Plataforma de desarrollo_
  De manera paralela a la consecución de pruebas, se terminó de escribir la primera versión del [Capítulo 4: Plataforma de desarrollo](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo4.tex) de la [memoria](https://github.com/dcampoamor/tfg-dcampoamor/tree/dcampoamor_main/memoria), a la espera de las posibles modificaciones a posteriori.

## SEMANA 75 (20/01/2025-26/01/2025)
* ### Actualización de la Wiki de Github
  A pesar de haber continuado realizando trabajos relacionados con el avance y desarrollo del proyecto, y de haber subido archivos y documentos períodicamente al [repositorio de GitHub](https://github.com/RoboticsURJC/tfg-dcampoamor/tree/main), dejando constancia de esto, la [Wiki](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki) no había sido actualizada desde el [Progreso octubre 2024](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-octubre-2024), por lo que se actualizó esta [Wiki](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki) hasta el [Progreso enero 2025](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2025) con los detalles de los avances que se habían realizado de manera semanal.