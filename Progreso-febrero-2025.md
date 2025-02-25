![Progreso febrero 2025](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Portada%20Febrero%202025.png)

__[SEMANA 76 (03/02/2025-09/02/2025)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2025#semana-76-03022025-09022025)__
* [Actualización de memoria](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2025#actualizaci%C3%B3n-de-memoria)

__[SEMANA 77 (10/02/2025-16/02/2025)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2025#semana-77-10022025-16022025)__
* [Actualización de memoria](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2025#actualizaci%C3%B3n-de-memoria-1)

* [Aplicación de correciones propuestos en la memoria](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2025#aplicaci%C3%B3n-de-correciones-propuestos-en-la-memoria-1)

__[SEMANA 78 (17/02/2025-23/02/2025)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2025#semana-78-17022025-23022025)__
* [Actualización de la Wiki de Github](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2025#actualizaci%C3%B3n-de-la-wiki-de-github)

* [Modificación del código en python para corregir errores](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2025#modificaci%C3%B3n-del-c%C3%B3digo-en-python-para-corregir-errores)

* [Pruebas de la distancia de las detecciones a la cámara](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2025#pruebas-de-la-distancia-de-las-detecciones-a-la-c%C3%A1mara)

* [Introducción en el código en python de la distinción por pantalla de las detecciones](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-febrero-2025#introducci%C3%B3n-en-el-c%C3%B3digo-en-python-de-la-distinci%C3%B3n-por-pantalla-de-las-detecciones)


## SEMANA 76 (03/02/2025-09/02/2025)
* ### Actualización de memoria
  Dada la extensión de la [memoria](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/memoria.pdf), se procedió a revisarla con tal de poder detectar apartados e información que en un principio de habían incluido en esta pero que realmente no eran imprescindibles para la explicación del proyecto, reduciendo de esta manera el número de páginas presentado. 

* ### Aplicación de correciones propuestos en la memoria
  Paralelamente a la actualización de la memoria, se procedió a aplicar las correciones propuestas de la misma en el [_Capítulo 1: Introducción_](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo1.tex), [_Capítulo 2: Estado del arte_](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo2.tex) y [_Capítulo 3: Objetivos_](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo3.tex).

## SEMANA 77 (10/02/2025-16/02/2025)
* ### Actualización de memoria
  Se continuó buscando la manera de resumir la [memoria](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/memoria.pdf) manteniendo la información necesaria para la correcta explicación y entendimiento del proyecto. Una vez realizadas estas modificaciones, se volvió a enviar al tutor del TFG para su verificación y corrección.

* ### Aplicación de correciones propuestos en la memoria
  Una vez recibidas estas correcciones tras la actualización de la memoria, se procedió a aplicarlas, incluyendo esta vez el [_Capítulo 4: Plataforma de desarrollo_](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo4.tex).

## SEMANA 78 (17/02/2025-23/02/2025)
* ### Actualización de la Wiki de Github
  A pesar de haber continuado realizando trabajos relacionados con el avance y desarrollo del proyecto, y de haber subido archivos y documentos períodicamente al [repositorio de GitHub](https://github.com/RoboticsURJC/tfg-dcampoamor/tree/main), dejando constancia de esto, la [Wiki](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki) no había sido actualizada desde el [Progreso enero 2025](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-enero-2025), por lo que se actualizó esta [Wiki](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki) con los detalles de los avances que se habían realizado de manera semanal.

* ### Modificación del código en python para corregir errores
  Debido a que cuando se mostraba por pantalla la distancia a la que se encontraba la deteccion, esta siempre era 200mm, siendo esto imposible puesto que se variaba la imagen de la fresa para comprobar si este valor cambiaba o  no, se decidió modificar el código [xmlrpc_deteccionfresas.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/xmlrpc_deteccionfresas.py) para poder solucionar esto.

  Este problema podía deberse a cómo se estaba obteniendo la posición de la cámara y cómo se estaba calculando la proyección de los puntos 2D a 3D, pudiendo tener varias posibilidades el origen de este. Por este motivo se verificó el valor de las coordenadas X,Y,Z con mensajes de depuración para ver si cambiaban, y de no ser así, y ser siempre los mismos, determinar que el problema podría estar en `backproject`.

  ```
  print(f"[DEBUG] Coordenadas de detección 3D: X={x_punto:.2f}, Y={y_punto:.2f}, Z={z_punto:.2f}")
  print(f"[DEBUG] Coordenadas de la cámara: X={x_cam:.2f}, Y={y_cam:.2f}, Z={z_cam:.2f}")
  ```
  De igual manera se imprimió por pantalla los valores de entrada de la función que calculaba esta distancia `calcular_distancia_3d` para asegurar que los cálculos eran correctos. 

  ```
  print(f"[DEBUG] Calculando distancia entre ({x_cam}, {y_cam}, {z_cam}) y ({x_punto}, {y_punto}, {z_punto})")
  ```

  

  


* ### Pruebas de la distancia de las detecciones a la cámara

* ### Introducción en el código en python de la distinción por pantalla de las detecciones