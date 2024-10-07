![Progreso septiembre 2024](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Portada%20Septiembre%202024.png)

__[SEMANA 61 (09/09/2024-15/09/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#semana-61-09092024-15092024)__
* [Elaboración del _Capítulo 2: Estado del arte_ de la memoria](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#elaboraci%C3%B3n-del-_cap%C3%ADtulo-2-estado-del-arte-_de-la-memoria)
* [Aplicación de correcciones del _Capítulo 1: Introducción_ de la memoria](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#aplicaci%C3%B3n-de-correcciones-del-cap%C3%ADtulo-1-introducci%C3%B3n-de-la-memoria)
* [Primeras pruebas de comunicación y uso de pinhole.py con robot real](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#primeras-pruebas-de-comunicaci%C3%B3n-y-uso-de-pinholepy-con-robot-real)

__[SEMANA 62 (16/09/2024-22/09/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#semana-62-16092024-22092024)__
* [Pruebas de comunicación y uso de pinhole.py con robot real](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#pruebas-de-comunicaci%C3%B3n-y-uso-de-pinholepy-con-robot-real)
* [Elaboración del _Capítulo 2: Estado del arte_ de la memoria](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#elaboraci%C3%B3n-del-cap%C3%ADtulo-2-estado-del-arte-de-la-memoria-1)

__[SEMANA 63 (23/09/2024-29/09/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#semana-63-22092024-29092024)__
* [Corrección ortográfica de los capítulos](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#correcci%C3%B3n-ortogr%C3%A1fica-de-los-cap%C3%ADtulos)
* [Elaboración del _Capítulo 3: Objetivos_ de la memoria](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#elaboraci%C3%B3n-del-cap%C3%ADtulo-3-objetivos-de-la-memoria)
* [Pruebas de comunicación y uso de pinhole.py con robot real](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#pruebas-de-comunicaci%C3%B3n-y-uso-de-pinholepy-con-robot-real-1)

__[SEMANA 64 (30/09/2024-06/10/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#semana-64-30092024-06102024)__
* [Pruebas de comunicación y uso de pinhole.py con robot real](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#pruebas-de-comunicaci%C3%B3n-y-uso-de-pinholepy-con-robot-real-1)
* [Elaboración del _Capítulo 3: Objetivos_ de la memoria](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#elaboraci%C3%B3n-del-cap%C3%ADtulo-3-objetivos-de-la-memoria)

## SEMANA 61 (09/09/2024-15/09/2024) 
* ### Elaboración del _Capítulo 2: Estado del arte_ de la memoria
  De manera paralela a la consecución de pruebas, se empezó a escribir el  [Capítulo 2: Estado del arte](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo2.tex) de la [memoria](https://github.com/dcampoamor/tfg-dcampoamor/tree/dcampoamor_main/memoria) del trabajo para añadir al [Capítulo 1: Introducción](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo1.tex) información más concreta de estudios y artículos relacionados con el tema principal del trabajo.

* ### Aplicación de correcciones del _Capítulo 1: Introducción_ de la memoria
  Tras las correcciones indicadas para este capítulo, se modificó siguiendo las directrices pertinentes.

* ### Primeras pruebas de comunicación y uso de pinhole.py con robot real
  Se llevaron a cabo pruebas con el programa [pinhole.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/cameraPibot/pinhole.py) y un robot real en modo simulación, de tal manera que, siguiendo utilizando el programa en python que detecta puntos de color verde, se ejecutó de manera paralela el programa [xmlrpc_server.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/XMLR%20PC/XMLRPC/python/xmlrpc_server.py) en el terminal del ordenador, mientras que en el propio robot se ejecutaba el programa de robot [xmlrpc_example.urp](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/XMLR%20PC/XMLRPC/xmlrpc_example.urp), habiendo sido modificados estos programas y no siendo los originales con los que se llevaba a cabo el ejemplo inicial recogido en el apartado [Pruebas de comunicación con robot mediante el método de llamada de procedimiento remoto XML-RPC](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-junio-2024#pruebas-de-comunicaci%C3%B3n-con-robot-mediante-el-m%C3%A9todo-de-llamada-de-procedimiento-remoto-xml-rpc) del [Progreso junio 2024](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-junio-2024).

  Después de seguir los distintos pasos pertinentes para poder comunicar el ordenador con el robot, se puedo observar que, a pesar de estar detectando puntos con el programa [pinhole.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/cameraPibot/pinhole.py) y de reflejarse en la terminal como tal, el robot no recibía estos puntos a pesar de existir la comunicación.

  ![Deteccion ptos pinhole](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Deteccion%20puntos%20prueba%20UR%20real.png)
  ![No pos](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/No%20se%20detectaron%20pos.png)

  Debido a esto, se intentó verificar que la conexión era buena realizando ping desde el ordenador al robot, obteniendo respuesta, por lo que se descartó un problema de conectividad.

  ![ping UR](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/ping%20UR.png) 

  Tras comprobar esto, se realizaron algunos cambios en los distontos programas y se volvió a probar, obteniendo que el robot únicamente se movía a la posición _Home_ o _Casa_ porque así estaba definido en el programa de robot. En el vídeo [Primeras pruebas con pinhole y robot real.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Primeras%20pruebas%20con%20pinhole%20y%20robot%20real.mp4) se puede observar como ejecutando el programa en el robot real en modo simulación por seguridad, se mueve a un punto representado con una esfera verde en los gráficos que correspondería a esta posición de _Casa_ .

  ![Primera prueba con robot real](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Primera%20prueba%20con%20pinhole%20y%20robot%20real.png)
  

  
## SEMANA 62 (16/09/2024-22/09/2024)  
* ### Pruebas de comunicación y uso de pinhole.py con robot real
  Debido a la imposibilidad de enviar correctamente las posiciones detectadas al robot, se siguió con esas pruebas.
  Esta vez se obtuvieron mensajes de error desde el robot.

  ![Error XMLRPC](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Error%20XMLRPC%20Fallo%20con%20excepcion.png)
 
  Este mensaje de error indica un fallo en la comunicación mediante XML-RPC, ya que el sistema no pudo transportar XML al servidor y obtener una respuesta, por lo que podría tratarse a varias razones: la conexión de red, el estado del servidor, puertos bloqueados y/o la aplicación del servidor.

  Dado que la semana anterior no se había tenido problemas con el puerto 50000, que estaba abierto y no estaba siendo bloqueado por un firewall o por configuraciones de seguridad, se comprobó que la dirección IP no era la correcta.

  Pese a cambiar la dirección IP del ordenador en el programa de robot y configurarla correctamente, no se consiguió que los puntos detectados por [pinhole.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/cameraPibot/pinhole.py) se enviaran correctamente al robot y este se moviera.

* ### Elaboración del _Capítulo 2: Estado del arte_ de la memoria
  Se terminó de escribir el [Capítulo 2: Estado del arte](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo2.tex) de la [memoria](https://github.com/dcampoamor/tfg-dcampoamor/tree/dcampoamor_main/memoria) del trabajo para añadir al [Capítulo 1: Introducción](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo1.tex) información más concreta de estudios y artículos relacionados con el tema principal del trabajo.
  
## SEMANA 63 (22/09/2024-29/09/2024) 
* ### Corrección ortográfica de los capítulos
  Se utilizó el comando _aspell_ para pasar el corrector ortográfico por el archivo LaTeX del [Capítulo 1: Introducción](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo1.tex), y se repitió el mismo procedimiento para pasarlo por el [Capítulo 2: Estado del arte](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo2.tex).

  ```
  aspell --mode=tex -c capitulo1.tex --language=es
  ```
  ![aspell](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/aspell%20LaTeX.png)
  ![correccion capitulo1](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/correccion%20aspell%20capitulo1.png)

* ### Elaboración del _Capítulo 3: Objetivos_ de la memoria
  De manera paralela a la consecución de pruebas, se empezó a escribir el  [Capítulo 3: Objetivos](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo3.tex) de la [memoria](https://github.com/dcampoamor/tfg-dcampoamor/tree/dcampoamor_main/memoria).


* ### Pruebas de comunicación y uso de pinhole.py con robot real
  Prosiguiendo con las pruebas con robot real, se introducieron algunos cambios en el ahora único programa [xmlr_server_primeraspruebas_robotreal.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/XMLR%20PC/XMLRPC/xmlr_server_primeraspruebas_robotreal.py) (que se siguió llamando [xmlrpc_server.py]() por la estructura de programación), y que combinaba los programas [pinhole.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/cameraPibot/pinhole.py) y [xmlrpc_server.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/XMLR%20PC/XMLRPC/python/xmlrpc_server.py) en un solo script, siguiendo los principales pasos:
    * Iniciar la captura de la cámara en `pinhole_openGL`.
    * Se usará la función `get_next_pose` del [xmlrpc_server.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/XMLR%20PC/XMLRPC/python/xmlrpc_server.py) para enviar los puntos detectados a través del servidor XML-RPC.  
  
  De esta manera se reducían las posibilidades de tener problemas en el envío de puntos desde un programa en python a otro por separado.
  Tras llevar a cabo esta combinación e intentar volver a ejecutar la aplicación, se obtuvieron mensajes de errores como los siguientes:

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Error%20XMLRPC%20cannot%20marshal%20class%20numpy%20float64%20objects.png)

  Este error se debía finalmente a que el servidor XML-RPC estaba intentando enviar un objeto de tipo `numpy.float64`, que no es compatible de forma directa con el protocolo XML-RPC. El protocolo solo admite tipos de datos nativos de Python, como `int` y `float`.

  Para solucionar este problema, se convirtió explícitamente los valores de `numpy.float64` a tipos de datos nativos de Python (`float`) antes de enviarlos al servidor XML-RPC, y se ajustó el código en la función `get_next_pose` para asegurar la conversión adecuada.

  Estas modificaciones para solventar el error expuesto, conducieron a otros errores como el `IndentationError: expected an indented block`, que indicaba un problema con la indentación del código, por lo que se revisó que la línea `global detected_points` estuviera dentro de la función `get_next_pose`. 

  Después de solucionar esto, se volvió a intentar ejecutar el programa, pero se seguían obteniendo mensajes de error distintos. Esta vez se trataba del siguiente:

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/%C3%8Dndice%20fuera%20de%20intervalo%20el%20tana%C3%B1o%20de%20la%20lista%20es%20inferior%20a%202.png)

  Este mensaje de error indicaba que se estaba intentando acceder a un índice de una lista (en este caso, `detected_points`) que no existe, porque la lista tiene menos elementos de los que se está intentando acceder. Para arreglar esto se revisó que la lista `detected_points` tuviera elementos `tuples` con al menos dos valores antes de intentar acceder a ellos, ya que la función debe manejar estos casos y evitar que el programa falle.

## SEMANA 64 (30/09/2024-06/10/2024)
* ### Pruebas de comunicación y uso de pinhole.py con robot real

  Para intentar solucionar el problema del _Índice fuera de intervalo, el tamaño de la lista es inferior a 2_ se llevaron a cabo algunas modificaciones en el programa de python, sin embargo, al volver a ejecutar el programa de python en la terminal y el mismo programa de robot en el robot, se obtuvo un nuevo mensaje de error.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Error%20de%20tipo%20La%20lista%20no%20tiene%20el%20tana%C3%B1o%206.png)

  Este error que mostraba la interfaz del robot indicaba que el programa está esperando una lista de 6 elementos, probablemente representando una posición completa en 3D (coordenadas X, Y, Z) y una orientación (Rx, Ry, Rz), que es el formato típico para definir una pose completa en el espacio tridimensional del robot, sin embargo, el servidor XML-RPC parece estaba enviando solo dos valores (X, Y) (que en principio son los unicos valores que se obtienen de la detección de puntos verdes), estando esperando el robot una pose completa de 6 elementos (X, Y, Z, Rx, Ry, Rz) para mover el brazo, por lo que se incluyeron estas variables en [xmlr_server_primeraspruebas_robotreal.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/XMLR%20PC/XMLRPC/xmlr_server_primeraspruebas_robotreal.py).
  
  Después de añadir las variables al programa en python y volver a ejecutar la aplicación, se obtuvieron los siguientes resultados:

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Pruebas%20funcionales%20pinhole%20y%20robot%20real%20un%20punto.png)

  El programa enviaba a las coordenadas del punto detectado al robot, y al cambiar el punto de posición, tras haber alcanzado el punto previo, el robot se movía a otro punto nuevo distinto.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Terminal%20de%20pruebas%20funcionales%20pinhole%20y%20robot%20real.png)

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Enviando%20la%20posicion%20detectada%20al%20robot.png)

  Esto ocurría de manera contínua, ya que el programa de robot estaba configurado para ejecutarse en bucle, por lo que, cuando no se detectaba ningún punto, tal y como programado, se mostraba por terminal, y el robot se movía a la posición determinada como _Home_ o _Casa_.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/No%20se%20detectaron%20posiciones%20esperando.png)

  Todo esto puede observarse en el vídeo [Pruebas funcionales pinhole y robot real un punto.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Pruebas%20funcionales%20pinhole%20y%20robot%20real%20un%20punto.mp4).

* ### Elaboración del _Capítulo 3: Objetivos_ de la memoria
   De manera paralela a la consecución de pruebas, se continuó escribiendo el  [Capítulo 3: Objetivos](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo3.tex) de la [memoria](https://github.com/dcampoamor/tfg-dcampoamor/tree/dcampoamor_main/memoria) reuniendo la información de las guías docentes del grado para definir las competencias empleadas durante la consecución del trabajo.