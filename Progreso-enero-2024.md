![Portada enero 2024](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Portada%20Enero%202024.png)

__[SEMANA 34 (01/01/2024-07/01/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2024#semana-34-01012024-07012024)__

* [Modificación del código de detección para evitar detecciones duplicadas](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2024#modificaci%C3%B3n-del-c%C3%B3digo-de-detecci%C3%B3n-para-evitar-detecciones-duplicadas)

* [Elaboración de la memoria](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2024#elaboraci%C3%B3n-de-la-memoria) 

## Semana 34 (01/01/2024-07/01/2024)
* ### Modificación del código de detección para evitar detecciones duplicadas
  Se utilizó en el código de detección de objetos del modelo entrenado previamente, el fragmento de código que se elaboró para que las coordenadas centrales de los recuadros de los objetos detectados por el modelo, se guardasen en una lista dinámica, para poder guardar todas las posiciones que se detecten en el momento, para el posterior envío de estas al robot con el uso de la lista [data/coco.names](https://github.com/puigalex/deteccion-objetos-video/blob/master/data/coco.names) que recogía los 80 objetos distintos pre entrenados que detecta el modelo [YOLO](https://pjreddie.com/darknet/yolo/)(You Only Look Once) y cuyo desarrollo se recoge en [Variaciones en programa para la detección de objetos por python](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-noviembre-2023#variaciones-en-programa-para-la-detecci%C3%B3n-de-objetos-por-python) del [Progreso de noviembre 2023](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-noviembre-2023)



* ### Elaboración de la memoria
  De manera paralela a la consecución de pruebas, se inició la elaboración de la [memoria](https://github.com/dcampoamor/tfg-dcampoamor/tree/dcampoamor_main/memoria) del trabajo.