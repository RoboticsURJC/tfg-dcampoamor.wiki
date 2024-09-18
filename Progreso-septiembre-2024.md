![Progreso septiembre 2024](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Portada%20Septiembre%202024.png)

__[SEMANA 61 (09/09/2024-15/09/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#semana-61-09092024-15092024)__
* [Elaboración del _Capítulo 2: Estado del arte_ de la memoria](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#elaboraci%C3%B3n-del-_cap%C3%ADtulo-2-estado-del-arte-_de-la-memoria)
* [Aplicación de correcciones del _Capítulo 1: Introducción_ de la memoria](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#aplicaci%C3%B3n-de-correcciones-del-cap%C3%ADtulo-1-introducci%C3%B3n-de-la-memoria)
* [Primeras pruebas de comunicación y uso de pinhole.py con robot real](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#primeras-pruebas-de-comunicaci%C3%B3n-y-uso-de-pinholepy-con-robot-real)

__[SEMANA 62 (16/09/2024-22/09/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-septiembre-2024#semana-62-16092024-22092024)__
* [Pruebas de comunicación y uso de pinhole.py con robot real]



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
  

  
## SEMANA 62 (16/09/2024-22/09/2024)  
* ### Pruebas de comunicación y uso de pinhole.py con robot real