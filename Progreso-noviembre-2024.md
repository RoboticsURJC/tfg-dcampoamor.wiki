![Progreso noviembre 2024](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/portadas/Portada%20Noviembre%202024.png)

__[SEMANA 68 (04/11/2024-10/11/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-noviembre-2024#semana-68-04112024-10112024)__
* [Pruebas con robot real de movimiento tras detección de puntos verdes]

## SEMANA 68 (04/11/2024-10/11/2024)
* ### Pruebas con robot real de movimiento tras detección de puntos verdes
Se siguieron realizando pruebas de movimiento del robot con detecciones, después de llevar a cabo también modificaciones en el código, buscando poder introducir en lugar de los puntos verdes, las detecciones de fresas mediante del uso de [YOLOv3](https://docs.ultralytics.com/es/models/yolov3/).

Para estos cambios, se intentó modificar en primer lugar el programa del robot, obteniendo tras ciertos cambios errores en el programa en ejecución como el siguiente:

![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Error%20de%20tipo%3A%20tipos%20de%20operando%20no%20compatibles.png)

Este error ocurre porque se está tratando de comparar dos tipos de datos incompatibles utilizando el operador ==. En el mensaje, se muestra que se intenta comparar una lista [0, 0, 0, 0, 0] con un objeto vacío [].

Para resolverlo, se ajustaron las variables adecuadamente antes de hacer la comparación en el programa.
