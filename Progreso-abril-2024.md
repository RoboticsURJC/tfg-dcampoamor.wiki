![Portada abril 2024](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Portada%20Abril%202024.png)

__[SEMANA 44 (01/04/2024-07/04/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abrill-2024#semana-44-01042024-07042024)__

* [Comprobación de los programas para calcular las coordenadas del mundo real a partir de coordenadas de imagen utilizando una única cámara calibrada basada en geometría analítica mediante un visualizador de puntos en vídeo](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abrill-2024#comprobaci%C3%B3n-de-los-programas-para-calcular-las-coordenadas-del-mundo-real-a-partir-de-coordenadas-de-imagen-utilizando-una-%C3%BAnica-c%C3%A1mara-calibrada-basada-en-geometr%C3%ADa-anal%C3%ADtica-mediante-un-visualizador-de-puntos-en-v%C3%ADdeo)

__[SEMANA 45 (08/04/2024-14/04/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abrill-2024#semana-45-08042024-14042024)__
* [Comprobación de los programas para calcular las coordenadas del mundo real a partir de coordenadas de imagen utilizando una única cámara calibrada basada en geometría analítica mediante un visualizador de puntos en vídeo](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abrill-2024#comprobaci%C3%B3n-de-los-programas-para-calcular-las-coordenadas-del-mundo-real-a-partir-de-coordenadas-de-imagen-utilizando-una-%C3%BAnica-c%C3%A1mara-calibrada-basada-en-geometr%C3%ADa-anal%C3%ADtica-mediante-un-visualizador-de-puntos-en-v%C3%ADdeo-1)

__[SEMANA 46 (15/04/2024-21/04/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abrill-2024#semana-46-15042024-21042024)__
* [Cambios en los ejes según la figura de referencia del documento seguido](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abrill-2024#cambios-en-los-ejes-seg%C3%BAn-la-figura-de-referencia-del-documento-seguido)

__[SEMANA 47 (29/04/2024-05/05/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abrill-2024#semana-47-29042024-05052024)__
* [Pruebas con otro script para calcular las coordenadas del mundo real a partir de coordenadas de imagen utilizando una única cámara calibrada basada en geometría analítica mediante un visualizador de puntos en vídeo](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-abrill-2024#pruebas-con-otro-script-para-calcular-las-coordenadas-del-mundo-real-a-partir-de-coordenadas-de-imagen-utilizando-una-%C3%BAnica-c%C3%A1mara-calibrada-basada-en-geometr%C3%ADa-anal%C3%ADtica-mediante-un-visualizador-de-puntos-en-v%C3%ADdeo)

## SEMANA 44 (01/04/2024-07/04/2024)
* ### Comprobación de los programas para calcular las coordenadas del mundo real a partir de coordenadas de imagen utilizando una única cámara calibrada basada en geometría analítica mediante un visualizador de puntos en vídeo

  Para poder corroborar que los resultados con los puntos ficticios son válidos y aceptables, se programó el script [CamaraPuntosVisualizador.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/CamaraPuntosVisualizador.py) en el que se utiliza la biblioteca OpenCV en Python para interactuar con la cámara USB conectada al ordenador. Este programa captura el vídeo en tiempo real de la cámara y muestra los puntos ficticios representados en el vídeo como círculos verdes con sus coordenadas correspondientes en texto.

  ![CamaraPuntosVisualizador Prueba Sin Camara](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/CamaraPuntosVisualizador%20Prueba%20Sin%20Camara.png)

  Una vez teniendo este script, sabiendo los vectores de rotación y traslación de la cámara, habrá que editarlos en el programa [get3Dpoint.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/Camera-Calibration-and-Backprojection/M-CAIT-2013/get3Dpoint.py), para poder con esos puntos ficticios ver qué resultados dan. Tras conocer los resultados de las coordenadas en el mundo real, ejecutaremos el programa [CamaraPuntosVisualizador.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/CamaraPuntosVisualizador.py)  en la cámara para ver donde se lleva a cabo la intersección del punto que se muestra por pantalla con los objetos del mundo real que se pueden ver a través de la cámara, se medirán las distancias reales a estos puntos que muestra el programa, y se compararán ambos resultados.

## SEMANA 45 (08/04/2024-14/04/2024)
* ### Comprobación de los programas para calcular las coordenadas del mundo real a partir de coordenadas de imagen utilizando una única cámara calibrada basada en geometría analítica mediante un visualizador de puntos en vídeo

  Ejecutando el programa [CamaraPuntosVisualizador.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/CamaraPuntosVisualizador.py) con la cámara web activa y enfocada sobre una mesa con una rotación en el _eje y_ de 41º, se observa la proyección de estos puntos sobre dicha mesa que hará de plano suelo.

  ![Puntos ejemplo sobre mesa (plano suelo)](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Puntos%20ejemplo%20sobre%20mesa%20(plano%20suelo).png)

  Conociendo y viendo estos puntos, y sabiendo que la altura a la que se encuentra la cámara es de 39 cm, se procede a medir las distancias de estos puntos desde la perpendicular de la cámara a la mesa, considerando este punto como origen, y siendo el _eje x_ el eje longitudinal de la mesa, y el _eje y_ el eje transversal de la misma.

  Una vez medido, se ejecuta el programa [get3Dpoint.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/Camera-Calibration-and-Backprojection/M-CAIT-2013/get3Dpoint.py) para poder comparar posteriormente los resultados.

  ![Resultados completos](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Resultados%20completos%20pruebas%20get3Dpoint.png)

  Todo esto se traslada a una tabla para poder comparar los resultados obtenidos:
  ![Comparacion](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Comparacion%20resultados%20ejemplos%20get3Dpoint%20con%20medidas%20reales.jpeg)

  Dados los resultados, se observa que para las coordenadas mundo, se obtienen valores negativos en el _eje x_ para todos los puntos, por lo que en el código del programa [get3Dpoint.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/Camera-Calibration-and-Backprojection/M-CAIT-2013/get3Dpoint.py) se modifica el apartado en el que se calcula la matriz de rotación a partir del vector de rotación, introduciendo los valores calculados de manera directa para esta matriz.

  ![Resultados get3Dpoint.py con rotation_matrix introducida manualmente.](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Resultados%20get3Dpoint.py%20con%20rotation_matrix%20introducida%20manualmente.png)

  Al llevar a cabo esto, se puede observar respecto a los resultados anteriores que en cuanto a los resultados varía poco, sin embargo, en esta ocasión sí que se consiguen valores positivos para las coordenadas en el _eje x_.

  ![Comparacion resultados](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Comparacion%20resultados%20get3Dpoint.py%20con%20rotation_matrix%20introducida%20manualmente.png)

  Esto es debido al signo con el cual se introduce el ángulo de rotación de la cámara a la hora de calcular el vector de rotación y la matriz de rotación R.

  
## SEMANA 46 (15/04/2024-21/04/2024)
* ### Cambios en los ejes según la figura de referencia del documento seguido
  
  Dado que los resultados seguían estando alejados de las medidas reales de las distancias, se revisó el documento [Real World Coordinate from Image Coordinate Using Single Calibrated Camera](https://doi.org/10.1007/978-3-642-40567-9_1), donde se tomó la figura de la geometría del modelo de cámara basado en el modelo de cámara estenopeica como referencia, para poder revisar si se habían supuesto bien los ejes sobre los que se produce la rotación de la cámara y los ejes en los que se tomaron las medidas.

  ![Geometría del modelo de cámara basado en el modelo de cámara estenopeica](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Geometr%C3%ADa%20del%20modelo%20de%20c%C3%A1mara%20basado%20en%20el%20modelo%20de%20c%C3%A1mara%20estenopeica.jpeg)

  Comparando esto con cómo se habían supuesto los ejes desde un inicio, se puede observar que no coinciden, por lo que es posible que debido a esto encontremos diferencias entre los resultados esperados y obtenidos.

  ![Geometría del modelo de Camara basado en el modelo de Camara estenopeica supuesta](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Geometr%C3%ADa%20del%20modelo%20de%20c%C3%A1mara%20basado%20en%20el%20modelo%20de%20c%C3%A1mara%20estenopeica%20supuesta.png)

  Siguiendo los ejes de coordenadas del modelo de cámara estenopeica como referencia, las distancias medidas sobre la mesa de las proyecciones de los puntos de ejemplo quedarían de la siguiente manera:

  ![Coordenadas Reales Rotacion Eje X Coord Mundo.](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Coordenadas%20Reales%20Rotacion%20Eje%20X%20Coord%20Mundo.png) 

  De igual manera, se contrastó la matriz de rotación sobre el eje x utilizada para los cálculos, encontrando en otras fuentas que en una de las posiciones de la matriz variaba un signo, dando lugar a los siguientes resultados para las dos variantes de la matriz de rotación.

  ![Matriz rotacion 1](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Matriz%20Rotacion%201.png)
  ![Resultados Matriz Rotacion 1 Eje X](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Resultados%20Matriz%20Rotacion%201%20Eje%20X.png)

  ![Matriz de rotacion 2](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Matriz%20Rotacion%202.png)
  ![Resultados Matriz Rotacion 2 Eje X](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Resultados%20Matriz%20Rotacion%202%20Eje%20X.png)
  
  Este hecho no influía en los resultados numéricos en cuanto a valores, coincidiendo los resultados de la primera matriz, en la que se utilizaba el ángulo como positivo para el cálculo del seno de este ángulo, con los resultados de la segunda matriz en la que el valor del ángulo del seno se utilizaba como negativo y viceversa. Esto es debido a las siguientes igualdades, que justamente son los cambios que podemos observar entre las dos matrices.

  ![Comparacion signos](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Comparacion%20signos%20angulos.png)

## SEMANA 47 (29/04/2024-05/05/2024)
* ### Pruebas con otro script para calcular las coordenadas del mundo real a partir de coordenadas de imagen utilizando una única cámara calibrada basada en geometría analítica mediante un visualizador de puntos en vídeo

  Dados los resultados, y viendo que a pesar de las pruebas realizadas, no se conseguía sacar nada en claro, y que los resultados experimentales obtenidos aún distaban bastante de los reales, se decidió seguir los pasos del repositorio de [Julia López](https://github.com/RoboticsURJC/tfg-jlopez/wiki), que basaba sus pruebas en el script [pinhole.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/cameraPibot/pinhole.py).

  Se ajustaron los parámetros necesarios para el uso del script con nuestro caso, entre los cuales se encontraban las variables globales, como el ancho y largo de la imagen, o la distancia focal y centro óptico de la cámara, junto con el ángulo que se encuentra rotado para el cálculo de la matriz de rotación y la altura de la cámara sobre la mesa para el cálculo de la matriz de traslación.

  ![Variables globales pinhole](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Variables%20globales%20pinhole.png)
  ![Valores de matrices a modificar pinhole](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Valores%20de%20matrices%20a%20modificar%20pinhole.png)

  También se cambió el rango de detección, para que, al ejecutar el script, se detectase el color amarillo del post-it sobre la cartulina blanca situada encima de la mesa, y que de este modo facilitase la detección.

  ![Deteccion amarillo](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Deteccion%20color%20amarillo.png)

  Se supuso el origen del sistema de _coordenadas mundo_ en la proyección vertical de la cámara sobre la mesa, y a partir de este origen, se intentaron llevar a cabo distintas pruebas, variando tanto el signo del ángulo de rotación de la cámara como el signo de la distancia de la cámara a la mesa, con tal de averiguar la orientación de los ejes para este script, y ver si los resultados obtenidos se asemejaban a la realidad. 
  
  Para empezar a tomar resultados, se utilizó una regla sobre la cual se iba variando la posición del post-it amarillo para ver la evolución de los datos obtenidos al respecto, y que se supuso que estaba situada sobre el eje X (dada la rotación de la cámara, se midió desde el origen de coordenadas hasta un punto en el que la regla empezaba a ser visible, de ahí los valores reales de las medidas)

  ![Pruebas pinhole unico eje](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Pruebas%20pinhole%20%C3%BAnico%20eje.png)

  ![Pruebas pinhole unico eje Z positiva](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Pruebas%20pinhole%20unico%20eje%20Z%20positiva.png)
  ![Pruebas pinhole unico eje Z negativa](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Pruebas%20pinhole%20unico%20eje%20Z%20negativa.png)
  
  Tras estas pruebas, también se fijo una posición en el que, en un principio, se había supuesto eje X del sistema de coordenadas mundo, para poder comprobar el eje restante. 

  ![Pruebas pinhole ambos ejes](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Pruebas%20pinhole%20ambos%20ejes.png)
  ![Pruebas pinhole ambos ejes Z positiva](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Pruebas%20pinhole%20ambos%20ejes%20Z%20positiva.png)
  ![Pruebas pinhole ambos ejes Z negativa](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Pruebas%20pinhole%20ambos%20ejes%20Z%20negativa.png)

  Con estos resultados, se puede observar, que la distancia (altura) a la que se encuentre la cámara sobre el plano suelo, deberá introducirse en negativo junto con el ángulo de rotación sobre el eje Y de la cámara en positivo, para que los resultados cuadren y que cuanto más se aleje el post-it amarillo, la distancia sea mayor, ya que lo que no puede variar es el origen del sistema de coordenadas, que se supuso en la vertical de la posición de la cámara. Por tanto, al conocer la dirección tanto del eje Z como que los resultados aumentan al alejar el post-it en dos de los ejes, se pueden deducir a cuál corresponde cada uno, ya que se debe cumplir la propiedad de la orientación dextrógira, en la cual se basa la regla de la mano derecha.

  ![Esquema disposicion pruebas](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Esquema%20disposicion%20pruebas.jpeg) 

  ![Esquema rotacion EJE Y camara](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Esquema%20rotaci%C3%B3n%20sobre%20EJE%20Y%20camara.png)

  Como se puede comprobar en este esquema, el eje X que se supuso en un principio, correspondería en realidad con el eje Y, quedando por tanto las medidas reales y las obtenidas de la siguiente manera, una vez fijado que la traslación de la cámara se tenía en cuenta para el eje Z negativo, y que para la rotación de la cámara se tomaba el valor positivo de este ángulo sobre el eje Y de la misma.
  
  ![pinhole cambio de ejes](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/pinhole%20resultados%20cambio%20de%20ejes.png)

  