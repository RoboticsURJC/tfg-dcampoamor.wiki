![Progreso junio 2024](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Portada%20Junio%202024.png)

__[SEMANA 51 (27/05/2024-02/06/2024](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2024#semana-51-27052024-02062024)__

* [Pruebas con OpenGL y generación de figuras geométricas mediante puntos](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-mayo-2024#pruebas-con-opengl-y-generaci%C3%B3n-de-figuras-geom%C3%A9tricas-mediante-puntos)


__[SEMANA 52 (03/06/2024-09/06/204)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-junio-2024#semana-52-03062024-09062024)__

* [Pruebas con OpenGL y generación de figuras geométricas mediante líneas](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-junio-2024#pruebas-con-opengl-y-generaci%C3%B3n-de-figuras-geom%C3%A9tricas-mediante-l%C3%ADneas)


## SEMANA 51 (27/05/2024-02/06/2024)
* ### Pruebas con OpenGL y generación de figuras geométricas mediante puntos
  Dado el problema que se daba a la hora de intentar modificar el programa [pinhole.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/cameraPibot/pinhole.py) para que en el mismo script también se reprodujeran las formas detectadas de un color definido en OpenGL, se optó por probar a elaborar en primer lugar un script en python que se denominó [OpenGL_Unificado.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/openglhw/OpenGL_Unificado.py), que utilizaba OpenGL y en el que se muestran las figuras geométricas que se formaban a partir de una serie de puntos recibidos (simulando los detectados). 

  ![Pruebas OpenGL_Unificado](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Pruebas%20OpenGL_Unificado.png)

  [Pruebas OpenGL_Unificado.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Pruebas%20OpenGL_Unificado.mp4) es el vídeo en el que se muestra el funcionamiento de este script, y en el cual se puede apreciar como en función de los puntos aleatorios que se generen, se genera de igual forma una figura geométrica distinta.


## SEMANA 52 (03/06/2024-09/06/2024)
* ### Pruebas con OpenGL y generación de figuras geométricas mediante líneas
  Tras comprobar como poder generar figuras geométricas a partir de puntos generados de manera aleatoria, simulando los puntos detectados, se pasó a volver a intentar reconstruir las figuras geométricas a partir de puntos, combinando el uso de OpenCV para la detección de líneas en frames de video en tiempo real y OpenGL para la representación de esas líneas en una ventana separada en el script [OpenGL_DeteccionLineas.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/openglhw/OpenGL_DeteccionLineas.py).

  ![OpenGL_DeteccionLineas](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/OpenGL_DeteccionLineas.png)

  

  
  