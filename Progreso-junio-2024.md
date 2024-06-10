![Progreso junio 2024](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Portada%20Junio%202024.png)

__[SEMANA 51 (27/05/2024-02/06/2024](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2024#semana-51-27052024-02062024)__

* [Pruebas con OpenGL y generación de figuras geométricas mediante puntos](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2024#pruebas-con-opengl-y-generaci%C3%B3n-de-figuras-geom%C3%A9tricas-mediante-puntos)


__[SEMANA 52 (03/06/2024-09/06/204)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-junio-2024#semana-52-03062024-09062024)__

* [Pruebas con OpenGL y generación de figuras geométricas mediante líneas](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-junio-2024#pruebas-con-opengl-y-generaci%C3%B3n-de-figuras-geom%C3%A9tricas-mediante-l%C3%ADneas)

* [Visión general de las interfaces de cliente del robot]()


## SEMANA 51 (27/05/2024-02/06/2024)
* ### Pruebas con OpenGL y generación de figuras geométricas mediante puntos
  Dado el problema que se daba a la hora de intentar modificar el programa [pinhole.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/cameraPibot/pinhole.py) para que en el mismo script también se reprodujeran las formas detectadas de un color definido en OpenGL, se optó por probar a elaborar en primer lugar un script en python que se denominó [OpenGL_Unificado.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/openglhw/OpenGL_Unificado.py), que utilizaba OpenGL y en el que se muestran las figuras geométricas que se formaban a partir de una serie de puntos recibidos (simulando los detectados). 

  ![Pruebas OpenGL_Unificado](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Pruebas%20OpenGL_Unificado.png)

  [Pruebas OpenGL_Unificado.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Pruebas%20OpenGL_Unificado.mp4) es el vídeo en el que se muestra el funcionamiento de este script, y en el cual se puede apreciar como en función de los puntos aleatorios que se generen, se genera de igual forma una figura geométrica distinta.


## SEMANA 52 (03/06/2024-09/06/2024)
* ### Pruebas con OpenGL y generación de figuras geométricas mediante líneas
  Tras comprobar como poder generar figuras geométricas a partir de puntos generados de manera aleatoria, simulando los puntos detectados, se pasó a volver a intentar representar lineas, combinando el uso de OpenCV para la detección de líneas en frames de video en tiempo real y OpenGL para la representación de esas líneas en una ventana separada en el script [OpenGL_DeteccionLineas.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/openglhw/OpenGL_DeteccionLineas.py).

  ![OpenGL_DeteccionLineas](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/OpenGL_DeteccionLineas.png)

  Este código, que pese a verse en la imagen que este script se llama _**pinhole_modificado_prueba.py**_ , finalmente se renombró como _**[OpenGL_DeteccionLineas.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/openglhw/OpenGL_DeteccionLineas.py)**_. Este programa combina OpenCV y OpenGL para capturar vídeo en tiempo real, detectar líneas y visualizarlas gráficamente. OpenCV captura frames de video de la cámara, detecta líneas y muestra el feed de la cámara en una ventana separada. Las líneas detectadas se almacenan en una variable global para su posterior uso en la visualización con OpenGL.

  OpenGL se encarga de renderizar las líneas detectadas en una ventana gráfica. Se inicializa y configura una ventana de OpenGL con GLUT, definiendo una función de renderizado (`draw_lines`) que limpia los buffers, configura la cámara virtual y dibuja las líneas en amarillo. Un temporizador actualiza y redibuja la ventana cada 16 milisegundos, asegurando una visualización continua y en tiempo real de las líneas detectadas. Este temporizador llama a la función de actualización de la cámara para obtener nuevas líneas y redibujar la ventana, manteniendo la representación sincronizada con el feed de video en tiempo real.
  
  En el vídeo [OpenGL_DeteccionLineas.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/OpenGL_DeteccionLineas.mp4) se puede ver como funciona este código.
  
* ### Visión general de las interfaces de cliente del robot