![Progreso agosto 2024](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Portada%20Agosto%202024.png)

__[SEMANA 57 (29/07/2024-04/08/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-agosto-2024#semana-57-29072024-04082024)__
* [Generación de figuras geométricas en OpenGL a partir de los puntos detectados por el programa pinhole.py](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-agosto-2024#generaci%C3%B3n-de-figuras-geom%C3%A9tricas-en-opengl-a-partir-de-los-puntos-detectados-por-el-programa-pinholepy)

__[SEMANA 58 (05/07/2024-11/08/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-agosto-2024#semana-58-05072024-11082024)__
* [Generación de figuras geométricas en OpenGL a partir de los puntos detectados por el programa pinhole.py](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-agosto-2024#generaci%C3%B3n-de-figuras-geom%C3%A9tricas-en-opengl-a-partir-de-los-puntos-detectados-por-el-programa-pinholepy-1)



## SEMANA 57 (29/07/2024-04/08/2024)
* ### Generación de figuras geométricas en OpenGL a partir de los puntos detectados por el programa pinhole.py
  Después de lo conseguido con [Detección de más de un objeto, proyección de sus centroides y cálculo de las distancias y coordenadas con pinhole.py](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-julio-2024#detecci%C3%B3n-de-m%C3%A1s-de-un-objeto-proyecci%C3%B3n-de-sus-centroides-y-c%C3%A1lculo-de-las-distancias-y-coordenadas-con-pinholepy), se probó a modificar el programa [pinhole_deteccionmultiple.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/cameraPibot/pinhole_deteccionmultiple.py) para que, el programa resultante capturase y procesase los puntos detectados y los mostrase en una ventana distinta utilizando OpenGL, en la que se utilizasen las capacidades de navegación, funciones y funcionalidades del programa [scene_navigation.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/camera/openglhw/scene_navegation.py). 

  Ejecutar ambas funcionalidades de manera simultánea (captura de cámara y visualización con OpenGL), fue posible gracias al **threading**. El threading es un concepto en la programación que permite que un programa ejecute múltiples operaciones dentro de un solo proceso, siendo una forma de realizar multitarea dentro de una aplicación, aprovechando el paralelismo en la ejecución de tareas. Basándome en esto, y tras probar diferentes formas de poder incluir las funciones de un programa en otro y hacerlos funcionar de manera simultánea, se llegó a conseguir que la detección de cuatro puntos verdes se vieran en la ventana con OpenGL de la siguiente manera:

  ![pinhole OpenGL](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/pinhole%20OpenGL.png)

  ![representacion puntos rojos OpenGL ](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Representaci%C3%B3n%20puntos%20OpenGL.png)

  Donde se pueden apreciar que los puntos detectados mediante la cámara, se reflejan en una ventana paralela utilizando OpenGL en color rojo, tal y como se señalan en la siguiente imagen (estos círculos rojos se han añadido a posterior con otro programa diferente para poder marcar los puntos detectados y representados en esa ventana).

  ![Señalamiento puntos](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Se%C3%B1alamiento%20de%20puntos%20rojos.png)

  Sin embargo, para hacer que estos puntos fueran más grandes y de un color con mayor contraste sobre el fondo de color negro, se ajustó el tamaño de los puntos y el color en la función `draw_points` dentro del código OpenGL. Estas modificaciones fueron las siguientes:

  * **glPointSize(5.0)**: Esta línea establece el tamaño de los puntos en 5.0, haciéndolos más grandes.
  * **glColor3f(0.0, 1.0, 0.0)**: Esta línea cambia el color de los puntos a verde, que tiene un mayor contraste con el fondo negro. 

  ![pinhole_openGL puntos](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/pinhole_openGL%20puntos.png)

  Se puede ver el proceso completo de la detección y representación de los puntos en el vídeo [pinhole_openGL puntos.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/pinhole_openGL%20puntos.mp4).

## SEMANA 58 (05/07/2024-11/08/2024
* ### Generación de figuras geométricas en OpenGL a partir de los puntos detectados por el programa pinhole.py
  Después de conseguir representar los puntos detectados, para unir los puntos detectados y formar una figura geométrica en la ventana de OpenGL, se modificó la función `draw_points` para que dibujase líneas entre los puntos detectados. Esto se logró utilizando `GL_LINES` o `GL_LINE_STRIP` en lugar de `GL_POINTS`.

  ![pinhole_openGL ventana union lineas](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/pinhole_openGL%20ventana%20union%20lineas.png)

  En esta versión del código, se ha añadido un bloque `glBegin(GL_LINE_STRIP)` y `glEnd()` dentro de la función `draw_points` para dibujar líneas que conectan los puntos detectados. Con esto, el código sigue dibujando los puntos con `GL_POINTS `para que los puntos individuales sean visibles, y luego se dibujan las líneas entre ellos para formar la figura geométrica. Sin embargo, con estas modificaciones, a pesar de conseguir que los puntos detectados se conectarán mediante líneas, formando una figura geométrica en la ventana de OpenGL, se unían sin formar una figura geométrica clara, tal y como se puede ver en la imagen anterior.

  Para asegurarnos de que la figura geométrica dibujada sea cerrada, se usó `GL_LINE_LOOP` en lugar de `GL_LINE_STRIP`. Esto conecta automáticamente el último punto con el primero, cerrando así la figura geométrica.

  ![pinhole_openGL ventana cuadrado openGL line loop](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/pinhole_openGL%20ventana%20cuadrado%20openGL%20line%20loop.png)

  
  