![Progreso noviembre 2024](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/portadas/Portada%20Noviembre%202024.png)

__[SEMANA 68 (04/11/2024-10/11/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-noviembre-2024#semana-68-04112024-10112024)__
* [Pruebas con robot real de movimiento tras detección de puntos verdes](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-noviembre-2024#pruebas-con-robot-real-de-movimiento-tras-detecci%C3%B3n-de-puntos-verdes)

__[SEMANA 69 (11/11/2024-17/11/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-noviembre-2024#semana-69-11112024-17112024)__
* [Modificaciones en el código para detección de fresas y movimiento de robot](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-noviembre-2024#modificaciones-en-el-c%C3%B3digo-para-detecci%C3%B3n-de-fresas-y-movimiento-de-robot)

__[SEMANA 70 (25/11/2024-01/12/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-noviembre-2024#semana-70-25112024-01122024)__
* [Modificaciones en el código para detección de fresas y movimiento de robot](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-noviembre-2024#modificaciones-en-el-c%C3%B3digo-para-detecci%C3%B3n-de-fresas-y-movimiento-de-robot-1)

## SEMANA 68 (04/11/2024-10/11/2024)
* ### Pruebas con robot real de movimiento tras detección de puntos verdes
  Se siguieron realizando pruebas de movimiento del robot con detecciones, después de llevar a cabo también modificaciones en el código, buscando poder introducir en lugar de los puntos verdes, las detecciones de fresas mediante del uso de [YOLOv3](https://docs.ultralytics.com/es/models/yolov3/).

  Para estos cambios, se intentó modificar en primer lugar el programa del robot, obteniendo tras ciertos cambios errores en el programa en ejecución como el siguiente:

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Error%20de%20tipo%3A%20tipos%20de%20operando%20no%20compatibles.png)

  Este error ocurre porque se está tratando de comparar dos tipos de datos incompatibles utilizando el operador ==. En el mensaje, se muestra que se intenta comparar una lista [0, 0, 0, 0, 0] con un objeto vacío [].

  Para resolverlo, se ajustaron las variables adecuadamente antes de hacer la comparación en el programa.

## SEMANA 69 (11/11/2024-17/11/2024)
* ### Modificaciones en el código para detección de fresas y movimiento de robot
  Para poder obtener la aplicación final y real de este proyecto, se modificó el código en Python, para poder pasar de [xmlrpc_server.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/XMLR%20PC/XMLRPC/python/xmlrpc_server.py) a [xmlrpc_fresas.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/xmlrpc_fresas.py), en el que se intentaba que se detectasen ya las fresas, en lugar de puntos verdes a través de filtro de color. 

  Durante estas modificaciones, a la hora de testear los cambios realizados, se obtuvieron distintos mensajes de error del tipo _NameError, AtributeError, TypeError_ o _FilenotFoundError_.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/AttributeError%20Namespace%20object%20has%20no%20attribute%20nms%20thres.png)

  El _**AttributeError: 'Namespace' object has no attribute 'nns_thres'**_ se debe a que la variable `nns_thres` no estaba definida dentro de las opciones del programa, a la hora de ejecutarlo en los argumentos, no esté siendo pasada cuando se ejecuta el script. 

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/FileNotFoundError%20No%20such%20file%20or%20directory%20weights%20yolov3.png)

  El error _**FileNotFoundError: No such file or directory: 'weights/yolov3.weights'**_ ocurría debido a que el archivo de pesos necesario (yolov3.weights) no se encuentraba en el directorio especificado, por lo que se verificó que la ruta al archivo de pesos fuera correcta y que el archivo existiese en esa ubicación. 

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/NameError%20name%20frame%20is%20not%20defined.png)
  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/NameError%20name%20loadCamera%20is%20not%20defined.png)
  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/NameError%20name%20opt%20is%20not%20defined.png)

  Estos errores del tipo _**NameError**_, ocurrían debido a que el código estaba intentando utilizar las variables` frame`, el método `loadCamera()` y la variable `detection`, no se habían definido previamente, donde la función no estaba presente o se requería alguna importación que contuviera esta función, o donde el método no estaba definido, respectivamente. Para todos estos, se consiguió solucionar modificando el código y añadiendo o llamando a estas funciones o variables, una vez cerciorado que existían y funcionaba esa parte correctamente.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/TypeError%20NoneType%20object%20is%20not%20subscriptable.png)

  Por último, el _**TypeError: 'NoneType' object is not subscriptable**_, ocurría debido a que se intentaba acceder al índice de un objeto que era `None`, es decir, que no contenía un valor válido, como lo es la variable `detection`, por lo que al intentar realizar operaciones sobre esa variable, se producía este error. Para poder solucionarlo, se modificó el programa para que esta variable se asignase correctamente y se pudiera acceder a los valores de esta que se requería.

  Una vez estos errores se solucionaron, se volvió a ejecutar el programa en la terminal del ordenador, obteniendo que esta vez el programa se ejecutaba sin ningún código de error aparente, sin embargo, no se detectaban ni recuadraban ninguna de las fresas que se podían observar a través de la cámara.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Conexion%20con%20servidor%20pero%20no%20deteccion.png)
  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/No%20deteccion%20xmlrpc_fresas.png)


## SEMANA 70 (25/11/2024-01/12/2024)
* ### Modificaciones en el código para detección de fresas y movimiento de robot
  Para poder solucionar que, pese a ejecutarse, no se detectasen las fresas, se modificó el código en Python, creando el código [xmlrpc_deteccionfresas.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/xmlrpc_deteccionfresas.py) y posteriormente el [xmlrpc_deteccionfresasv1.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/xmlrpc_deteccionfresasv1.py).
  