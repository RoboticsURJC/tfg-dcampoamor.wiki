![Progreso diciembre 2024](https://github.com/dcampoamor/tfg-dcampoamor/blob/dcampoamor_main/img/portadas/Portada%20Diciembre%202024.png)

__[SEMANA 70 (25/11/2024-01/12/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2024#semana-70-25112024-01122024)__
* [Modificaciones en el código para detección de fresas y movimiento de robot](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2024#modificaciones-en-el-c%C3%B3digo-para-detecci%C3%B3n-de-fresas-y-movimiento-de-robot)

__[SEMANA 71 (02/12/2024-08/12/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2024#semana-71-02122024-08122024)__
* [Pruebas con el nuevo código para detección de fresas y comunicación con el robot](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2024#pruebas-con-el-nuevo-c%C3%B3digo-para-detecci%C3%B3n-de-fresas-y-env%C3%ADo-de-coordenadas-al-robot)

* [Modificaciones en el formato de las detecciones](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2024#modificaciones-en-el-formato-de-las-detecciones)

* [Añadidos del _Capítulo 3: Objetivos_ y elaboración del _Capítulo 4:Plataforma de desarrollo_](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2024#a%C3%B1adidos-del-cap%C3%ADtulo-3-objetivos-y-elaboraci%C3%B3n-del-cap%C3%ADtulo-4plataforma-de-desarrollo)

__[SEMANA 72 (09/12/2024-15/12/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2024#semana-72-09122024-15122024)__

* [Elaboración del _Capítulo 4: Plataforma de desarrollo_](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2024#elaboraci%C3%B3n-del-cap%C3%ADtulo-4-plataforma-de-desarrollo)

* [Pruebas de comunicación y envío de posiciones al robot](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2024#pruebas-de-comunicaci%C3%B3n-y-env%C3%ADo-de-posiciones-al-robot)

__[SEMANA 73 (23/12/2024-29/12/2024)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2024#semana-73-23122024-29122024)__

* [Desarrollo e impresión de topes para pruebas con la cámara integrada del ordenador](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2024#desarrollo-e-impresi%C3%B3n-de-topes-para-pruebas-con-la-c%C3%A1mara-integrada-del-ordenador)

* [Elaboración del _Capítulo 4: Plataforma de desarrollo_](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-diciembre-2024#elaboraci%C3%B3n-del-cap%C3%ADtulo-4-plataforma-de-desarrollo)

## SEMANA 70 (25/11/2024-01/12/2024)
* ### Modificaciones en el código para detección de fresas y movimiento de robot
  Para poder solucionar que, pese a ejecutarse, no se detectasen las fresas, se modificó el código en Python, creando el código [xmlrpc_deteccionfresasv1.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/xmlrpc_deteccionfresasv1.py) y posteriormente el [xmlrpc_deteccionfresas.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/xmlrpc_deteccionfresas.py).

## SEMANA 71 (02/12/2024-08/12/2024)
* ### Pruebas con el nuevo código para detección de fresas y comunicación con el robot
  Durante las modificaciones de código, a la hora de testear su funcionamiento, se obtuvieron diferentes errores, principalmente  del tipo _AttributeError_, _TypeError_ y _RuntimeError_, al igual que, debido a que se intentó incluir durante estas pruebas también la parte de conexión con el robot para la comunicación con el programa en Python, también se produjeron ciertos problemas derivados de los cambios necesarios para que esto se pudiera producir. 

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/TypeError%3A%20pic%20should%20be%20PIL%20Image%20or%20ndarray%20got%20class%20torch%20tensor.png)
 
  Se obtuvo el error _**TypeError: pic should be PIL Image or ndarray. Got <class 'torch.Tensor'>**_ , debido a que el código intentaba convertir un tensor de PyTorch en una imagen, pero el tipo de dato no era el esperado, tratando un tensor de PyTorch como si fuera una imagen en formato PIL o ndarray. Para solucionarlo se convirtió explícitamente el tensor de PyTorch a un formato de imagen adecuado antes de pasarlo a cualquier operación que espere una imagen (numpy.ndarray).

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/AttributeError%3A%20Image%20object%20has%20no%20attribute%20shape.png)

  Al igual que el anterior error, el _**AttributeError: 'Image' object has no attribute 'shape'**_ indicaba que el objeto `Image` que se estaba utilizando no tenía el atributo `shape`, ya que probablemente era un objeto de tipo `PIL.Image` y no un `numpy.ndarray`. La solución fue convertir la imagen a un formato adecuado (como un `numpy.ndarray`) antes de acceder a sus atributos como `shape`.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/AttributeError%3A%20numpyndarray%20object%20has%20no%20attribute%20dim.png)

  _**AttributeError: numpy.ndarray object has no attribute 'dim'**_ es un error que se dió debido a que el código intentaba acceder al atributo `dim` de un objeto `numpy.ndarray`, siendo `ndarray.ndim` el atributo correcto para obtener las dimensiones de un array en NumPy, no `ndarray.dim`, por lo que se solucionó modificandolo en el código, para obtener las dimensiones del array.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/AttributeError%3A%20tuple%20object%20has%20no%20attribute%20unsqueeze.png)
  
  El _**TypeError: 'tuple' object has no attribute 'unsqueeze'**_ indicaba que se intentó llamar al método `unsqueeze` en un objeto de tipo `tuple`, pero este método solo estaba disponible para tensores de PyTorch, no para tuplas, por lo que se configuró para que el objeto que fuera un tensor de PyTorch antes de llamar a este método.

  Tras estos cambios, se obtuvo un código de error _**RuntimeError: CUDA error: out of memory**_, causado por la falta de memoria en la GPU para realizar las operaciones necesarias. Esto sucedía ya que, el modelo de YOLO y/o el vídeo que se estaba procesando en tiempo real consumían demasiados recursos para la memoria disponible en la GPU. 

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/CUDA%20out%20of%20memory.png)

  Por lo que se consultó el uso de la GPU mediante la herramienta nvidia-smi para poder ajustar el código en consecuencia,  observando que los procesos de Python estaban consumiendo la mayor parte de la memoria de la GPU, ocupando aproximadamente 3126 MiB, lo que representa un uso significativo del total disponible.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/nvidia-smi.png)

  Con todo esto, se consideró procesar el video en CPU en lugar de GPU, aunque esto podría influenciar en la velocidad del procesamiento del vídeo y la detección, siendo más lento. Después de realizar este cambio, se volvió a intentar ejecutar el programa, sin embargo, se obtuvieron esta vez problemas con la identación en ciertos bloques del código relacionados con la configuración del servidor, cuya solución fue revisar el código en la línea mencionada (línea 157 en este caso) y confirmar que la indentación fuera correcta, modificando los espacios o tabulaciones que causaban que Python no interpretase correctamente el bloque de código,y aunque no se reflejaban problemas con la conexión al servidor, no se habría la cámara ni se podía comprobar si se realizaban correctamente las detecciones. 

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/IdentationError%3A%20unexpected%20indent.png)
  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Conexion%20con%20servidor%20pero%20no%20deteccion.png)

* ### Modificaciones en el formato de las detecciones  
  
  Una vez solucionado estos problemas, se ejecutó de nuevo el código, obteniendo detecciones a través de la cámara. Viendo el formato del texto y el recuadro de las detecciones, se decidió ir modificando esto junto con el formato de los print que mostraban por la terminal el estado del programa y las detecciones, por lo que se tuvieron diferentes versiones, en las que se fueron variando tanto el color como el grosor de los recuadros y el texto de la clase detectada, el umbral de confianza del modelo para esa detección y los datos y la forma de estos datos que se mostraban por pantalla una vez se estaba ejecutando el programa.
  
  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/Prueba%20union%20programas%20deteccion%20y%20coordenadas%20prints.png)
  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/Prueba%20union%20programas%20deteccion%20y%20coordenadas.png) 
  
  En primer lugar, se quiraron las coordenadas de las detecciones de la ventana en la que se mostraban estas y se fue cambiando el color del texto y el recuadro junto con el grosor del mismo.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/Primera%20modificacion%20cuadro%20deteccion%20xmlrpc_deteccionfresas.png)
 
  En los vídeos [xmlrpc_deteccionfresasv1.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/xmlrpc_deteccionfresasv1.mp4) y [xmlrpc_deteccionfresas recuadro sin editar.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/xmlrpc_deteccionfresas%20recuadro%20sin%20editar.mp4) se muestra como tras realizar algunos cambios, el color azul se diferencia sin problema, pudiendo ver la detección, sin embargo, el grosor del umbral de la detección es demasiado grande, y en las detecciones en las que el recuadro es pequeño, se solapa el texto de la clase con el del umbral, impidiendo poder verlo de una manera clara.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/Pruebas%20deteccion%20fresas%20y%20obtencion%20coordenadas%20varios%20codigos.png)

  Tras cambiar los parámetros para poder arreglar esto, se fijó el color azul y el grosor del texto en 2, y se obtuvieron los resultados que se pueden ver en el vídeo [xmlrpc_deteccionfresas con texto en recuadro arreglado.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/xmlrpc_deteccionfresas%20con%20texto%20en%20recuadro%20arreglado.mp4) o en [Pruebas xmlrpc_deteccionfresas.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/Pruebas%20xmlrpc_deteccionfresas.mp4).

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/Par%C3%A1metros%20caja%20detecci%C3%B3n%20fresas.png)
  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/python/Prueba%20deteccion%20coord%20xmlrpc_deteccionfresas.png)
  
* ### Añadidos del _Capítulo 3: Objetivos_ y elaboración del _Capítulo 4:Plataforma de desarrollo_

  Se terminó de escribir el [Capítulo 3: Objetivos](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo3.tex) de la [memoria](https://github.com/dcampoamor/tfg-dcampoamor/tree/dcampoamor_main/memoria) y se inició la escritura del [Capítulo 4: Plataforma de desarrollo](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo4.tex) sobre las distintas
plataformas de desarrollo, tanto hardware como software, que han facilitado el logro de los objetivos del [Capítulo 3: Objetivos](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo3.tex).

## SEMANA 72 (09/12/2024-15/12/2024)
* ### Elaboración del _Capítulo 4: Plataforma de desarrollo_

  De manera paralela a la consecución de pruebas, se continuó escribiendo el [Capítulo 4: Plataforma de desarrollo](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo4.tex) de la [memoria](https://github.com/dcampoamor/tfg-dcampoamor/tree/dcampoamor_main/memoria) reuniendo la información y los detalles del hardware y software utilizado en la consecución del trabajo.  

* ### Pruebas de comunicación y envío de posiciones al robot
  
  Se empezaron a realizar pruebas del envío de las posiciones de las detecciones de las fresas con el robot real, a partir del código [xmlrpc_deteccionfresas.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/xmlrpc_deteccionfresas.py), aunque en las primeras pruebas se le volvió a cambiar el nombre a [xmlrpc_server.py]() ya que se creía que algunos problemas pudieran venir del nombre del archivo, aunque luego se verificó que no era así, volviendo a retomarse el de [xmlrpc_deteccionfresas.py](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/xmlrpc_deteccionfresas.py), para corroborar si el robot era capaz de ir al punto correcto.

  En los primeros intentos, se obtuvieron errores relacionados con la función `get_next_pose` como _**NameError: name 'get_next_pose' is not defined**_, que ocurría porque el programa intentaba registrar la función en el servidor XML-RPC, pero no se encuentraba esa función definida en el código en el momento en que se intentaba registrar, por lo que se modificó el código para poder tener bien definida la función `get_next_pose`.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/NameError%3A%20name%20get_next_pose%20is%20not%20defined.png)

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/server.registrer_function(get_next_pose%2C%22get_next_pose%22).png)
  
  De igual manera, se obtuvo el _**[ERROR] No se pudo enviar la posición al robot: name 'result' is not defined**_, ya que se habían introducido mensajes de depuración o mensajes de debug para verificar el correcto funcionamiento del código, donde la variable `result` no estaba definida y se intentaba hacer uso de la variable `result` para enviar las coordenadas del punto detectado al robot a través del servidor XML-RPC, pero nunca se asigna o inicializa esa variable. Para poder solucionarlo, en lugar de `result`, se enviaron las coordenadas de la posición directamente.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/ERROR%20Name%20result%20is%20not%20defined.png)
  
  En cuanto a problemas obtenidos en la interfaz del robot, se produjeron varios errores como: _**XMLRPC: Fallo con l código de error 1: <class 'TypeError'>: "cannot marshal None unless allow_none is enabled"**_, debido a que el sistema intentaba enviar un valor `None` (un valor nulo) mediante el método XML-RPC, y este tipo de valores no son permitidos a menos que la opción `allow_none` esté habilitada. Para solventar esto, se revisó que todas las variables que se enviaban tuvieran valores válidos antes de enviarlas, evitando que se enviasen valores nulos.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/XMLRPC%3A%20Fallo%20con%20el%20codigo%20de%20error%201%20%3Cclass%20TypeError%3E%20cannot%20marshal%20None%20unless%20allow_none%20is%20enabled%20Pantalla%20completa.png)

  _**XMLRPC: Fallo con el código de error 1: <class 'NameError'>:name 'done_pose' is not defined**_, que significaba que la variable o función `done_pose` reflejada en el código en Python no había sido definida o no estaba en el alcance del programa del robot en el momento en que se intentaba utilizar, por lo que se revisó el código y se modificó para solucionarlo.
  
  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/XMLRPC%3A%20Fallo%20con%20el%20codigo%20de%20error%201%20%3Cclass%20NameError%3E%20name%20done_pose%20is%20n%20ot%20defined.png)

  _**Error de tipo: La variable de tipo "Matrix" no puede indexarse**_, que surgía ya que se estaba intentando indexar una variable de tipo Matrix, lo cual no era posible porque las matrices no pueden ser indexadas como listas o arrays. Por este motivo,se cambió la manera de facilitar los datos al programa de robot, para poder acceder a sus elementos de manera correcta.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Error%20de%20tipo%3A%20La%20variable%20de%20tipo%20Matrix%20no%20puede%20indexarse.png)

  _**Error de tipo: La variable de tipo "Bool" no puede indexarse**_, ya que se intentó indexar una variable de tipo booleano (`True` o `False`), lo cual no es posible porque los valores booleanos no tienen elementos que puedan ser indexados.
Como los errores anteriores, se solucionó revisando las variables utilizadas y cambiando el tipo de varible, ya que, al necesitar acceder a elementos dentro de una lista o matriz, la variable debía ser de tipo lista, no booleana.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Error%20de%20tipo%3A%20La%20variable%20de%20tipo%20Bool%20no%20puede%20indexarse%20UR.png)
  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/Error%20de%20tipo%3A%20La%20variable%20de%20tipo%20Bool%20no%20puede%20indexarse.png)

  Por último, también se obtuvo un error relacionado con la función `get_next_pose()` en la interfaz del propio robot, más concretamente el error _**XMLRPC: Fallo con el código de error 1: <class 'TypeError'>: get_next_pose() missing 1 required positional argument: 'positions'**_, puesto que requería un argumento llamado `positions` que no se estaba proporcionando. Para poder solucionar esto, se estructuró el código de otra manera, puesto que la función `get_next_pose()` no debería tener argumentos de entrada.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/XMLRPC%3A%20Fallo%20con%20el%20codigo%20de%20error%201%20%3Cclass%20TypeError%3E%20get_next_pose()%20missing%20required%20positional%20argument%20positions.png)

  Tras solucionar estos problemas, se consiguió realizar pruebas de detección de fresas y envío de las coordenadas al robot y comprobar si el robot recibía estas coordenadas correctamente y se movía tras la recepción de las coordenadas. 

  En estas pruebas, hubo problemas al principio, a la hora de recibir las coordenadas a través de la variable `next_pose`. 

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/No%20actualizacion%20next_pose.png)

  Este problema sucedía ya que no se recibía ninguna coordenada, tal y como se puede ver en el vídeo [Problemas en envio de posiciones de detecciones de fresa a UR.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Problemas%20en%20envio%20de%20posiciones%20de%20detecciones%20de%20fresa%20a%20UR.mp4), pero finalmente, este problema se consiguió solucionar, como se muestra en el vídeo [Pruebas deteccion de fresas y envio posiciones a UR.mp4](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Pruebas%20deteccion%20de%20fresas%20y%20envio%20posiciones%20a%20UR.mp4). 

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/%5BTerminal%5D%20pruebas%20deteccion%20fresas%20y%20envio%20de%20posiciones%20a%20UR.png)
  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/Primeras%20pruebas%20deteccion%20de%20fresas%20y%20envio%20de%20posiciones%20a%20UR.png)


## SEMANA 73 (23/12/2024-29/12/2024)
* ### Desarrollo e impresión de topes para pruebas con la cámara integrada del ordenador
  Ya que estas pruebas, por comodidad, se realizaban con la cámara integrada del ordenador, para poder comprobar si las detecciones se realizaban correctamente, y poder cargar los parámetros intrínsecos y extrínsecos de la cámara correctamente, conociendo la altura y el ángulo con el que se encuentra, apuntando al objetivo, se diseñaron e imprimieron varios topes con el programa [Autodesk Fusion 360](https://www.autodesk.com/es/products/fusion-360/overview?us_oa=dotcom-us&us_si=9bab3cb1-3fb0-4b15-844b-53284d908970&us_pt=NINVFUS&us_at=%5Bobject%20Object%5D&term=1-YEAR&tab=subscription&plc=FSN), para poder inclinar la tapa superior del ordenador con un ángulo conocido, y poder introducir posteriormente este valor en el código.

  ![](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/Camera/Tope30.jpeg)

  Los archivos para su impresión en PLA con una impresora 3D son [CCR10S_Tope30.gcode](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/aux/CCR10S_Tope30.gcode) y [CCR10S_Tope55.gcode](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/aux/CCR10S_Tope55.gcode), ya que se hicieron estos dos topes con distintos valores de inclinación. 


* ### Elaboración del _Capítulo 4: Plataforma de desarrollo_
  Se continuó escribiendo el [Capítulo 4: Plataforma de desarrollo](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/memoria/capitulos/capitulo4.tex) de la [memoria](https://github.com/dcampoamor/tfg-dcampoamor/tree/dcampoamor_main/memoria) reuniendo la información y los detalles del hardware y software utilizado en la consecución del trabajo.  
  