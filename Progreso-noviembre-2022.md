![Progreso noviembre 2022](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Portada%20Noviembre%202022.png)

# Índice 

__[SEMANA 1 (14/11/2022-20/11/2022)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-noviembre-2022/_edit#semana-1-14112022-20112022)__

* [Lecturas realizadas](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-noviembre-2022/_edit#lecturas-realizadas)
* [Instalación Ubuntu](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-noviembre-2022/_edit#instalaci%C3%B3n-ubuntu)
* [Problemas encontrados](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-noviembre-2022/_edit#problemas-encontrados)

__[SEMANA 2 (21/11/2022-27/11/2022)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-noviembre-2022/_edit#semana-2-21112022-27112022)__

## Semana 1 (14/11/2022-20/11/2022)
<p> La primera semana se dedicó principalmente a la búsqueda de artículos y bibliografía que pudiera ser útil y que terminase de ayudarme a la hora de elegir el aspecto concreto relacionado con la robótica agrícola en la que poder desarrollar este trabajo de fin de grado. Así mismo, también se dedicó en la búsqueda de información y la familiarización con varias herramientas necesarias para este trabajo y que desconocía de antemano.</p>

* #### Lecturas realizadas: 
  [Agricultural Robotics for Field Operations](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/docs/Agricultural%20Robotics%20for%20Field%20Operations.pdf)

* #### Instalación Ubuntu: 
  Dada la importancia de tener Ubuntu como sistema operativo, los programas instalados la primera semana fueron aquellos necesarios para 
  poder llevar a cabo el _dual boot_ junto con Windows tras descargar la iso correspondiente. <br>
  * [Ubuntu 18.04.6 LTS](https://releases.ubuntu.com/18.04/): Se llevó a cabo la descarga de la ISO de la versión desktop 18.04.6 LTS. 
  * [Rufus](https://rufus.ie/es/) : Para formatear un USB y prepararlo como USB de arranque de la ISO.
  * _Tutoriales e información utilizada:_ Se utilizaron tanto los documentos oficiales de la página de Ubuntu 
    [How to install Ubuntu desktop 18.04](https://ubuntu.com/tutorials/install-ubuntu-desktop-1804#1-overview) como otras páginas en las que 
    se explicaba [Cómo instalar Linux junto a Windows 10 en un mismo ordenador](https://www.xataka.com/basics/como-instalar-linux-a-windows-10-ordenador).

* #### Problemas encontrados:
  Intentando arrancar Ubuntu desde la memoria USB para su instalación se produce el siguiente fallo de la ACPI BIOS, impidiendo la 
  instalación del sistema operativo. 

![ACPI BIOS Error](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/bugs/ACPI%20BIOS%20Error.jpeg)

## Semana 2 (21/11/2022-27/11/2022)

Esta semana se dedicó a buscar la solución a los problemas encontrados a la hora de intentar instalar Ubuntu. <br>
Para ello se buscó información en varias paǵinas web y foros, pudiendo solucionarlo gracias al foro [ask ubuntu](https://askubuntu.com/questions/1258641/after-grub-appears-i-see-acpi-bios-error-messages-before-ubuntu-20-04-starts-nor) para poder arrancar Ubuntu 18.04 y poder instalarlo, y al vídeo de Youtube [Reparar ACPI Error Debian y Ubuntu](https://youtu.be/WoJE0e8zrD0) para que este error no sucediera cada vez que reiniciásemos el equipo o quisiéramos acceder a Ubuntu. 
