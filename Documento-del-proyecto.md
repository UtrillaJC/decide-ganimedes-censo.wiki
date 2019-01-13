# Gestión del censo en Decide-Ganímedes

## Grupo 1

## ID de opera: [129](http://opera.eii.us.es/egc/public/trabajo/ver/id/129)

## Miembros del grupo

* [Ortiz Calleja, Jesús](https://github.com/Iriabow): 5
* [Ramírez González, Marta](https://github.com/chainwarden16): 5
* [Romero Esparraga, David](https://github.com/davidromesp): 5
* [Utrilla Martín, Juan Carlos](https://github.com/UtrillaJC): 5

## Resumen

El equipo de Decide-Ganimedes-Censo ha desarrollado todo su trabajo sobre el subsistema Censo de Decide-Ganimedes. Para ello se han realizado varias mejoras: Importación y Exportación del Censo a CSV, varios tipos de filtros (por edad, por sexo, por edad, por todos los usuarios existentes) incluido un filtro personalizado y un script que simplifica la gestión de los contenedores de Docker.

## Introducción del contexto

Dentro de lo que es todo el sistema de votaciones de Decide-Ganimedes, el censo es una parte importante. Este subsistema se encarga de registrar todas aquellas personas que pueden acceder **antes del comienzo** de una votación. 

Algunos de los cambios propuestos han consistido en simplificar el procedimiento de censado de personas se han incluido múltiples filtros que facilitan esta tarea y la importación y exportación del censo para mejorar la integración con otros sistemas y viceversa.

## Descripción del sistema

La aplicación de Decide-Ganimedes es una aplicación basada en el framework de [Django](https://www.djangoproject.com/) que ha sido desarrollado para la realización de votaciones. Se subdivide en múltiples módulos interconectados entre sí a través de una API. En el siguiente pueden visualizar todos los submódulos que participan:

<p align="center">
  <img width="60%" heigth="60%" src="https://user-images.githubusercontent.com/9322398/51086094-60279d00-1742-11e9-8d23-c1d42f092876.png">
</p>

<p align="center">
  <b>Fuente:</b> <a href="https://1984.lsi.us.es/wiki-egc/images/egc/6/6e/00-Decide1718.pdf">Esquema general de la aplicación</a>
</p>

A continuación describimos la función que realiza cada submodulo:

 - **Auth**: controla toda la autenticación del sistema y sus votantes. 
 - **Votación**: gestiona cada una de las votaciones que se van a realizar en el sistema y su estado (iniciada, finalizada, ...) y recuenta los resultados.
 - **Censo**: controla quien vota y quien ha votado mientras una votación esté abierta.
 - **Cabina**: controla donde entrará el votante para emitir su voto.
 - **Mixnet**: encargada de la parte criptográfica. Consiste en una red de ordenadores (1 a n) que comparten una clave en la que sólo se podrán descifrar los votos una vez todos se pongan de acuerdo.
 - **PostProc**: en este módulo, una vez que se tienen los votos, se aplican una serie de reglas que generan un resultado coherente. Las reglas que se apliquen pueden ser muy variadas (simple, ley de paridad, ley de d'Hondt,...).
 - **Visualización**: se encarga principalmente del frontend de la aplicación en donde mostramos los resultados obtenidos mediante gráficas o tablas). 
 - **Store**: se encarga del almacenamiento de los datos en la base de datos.

### Mejoras implementadas

Aunque ya se ha definido en otras secciones, en el subsistema censo se han implementado las siguientes mejoras:

- **Filtros avanzados**: para simplificar la elaboración del censo para una votación, se han implementado múltiples filtros que realizan esta tarea por nosotros. Algunos de estos filtros son por edad, por sexo y un filtrado personalizado que permite utilizar varios de estos filtros. Para ello, se han implementado una serie de funciones en `views.py` y una serie de plantillas en el directorio templates a partir de las mejoras realizadas por el módulo de autenticación en el usuario (añadiendo y eliminando nuevos atributos).  Esta mejora ha sido implementada por [Jesús Ortiz](https://github.com/Iriabow), [Juan Carlos Utrilla](https://github.com/UtrillaJC) y [David Romero](https://github.com/davidromesp). 

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51086760-ecd65900-174a-11e9-949c-5edd85e3e19c.png">
</p>

  <p align="center">
  <img width="70%" heigth="70%" src="https://user-images.githubusercontent.com/9322398/51086827-70904580-174b-11e9-83cb-7ccbb41a73dc.png">
</p>

  <p align="center">
  <img width="70%" heigth="70%" src="https://user-images.githubusercontent.com/9322398/51086901-6b7fc600-174c-11e9-8562-902d93835060.png">
</p>

- **Importación y exportación de censos**: para poder gestionar mejor los censos de la aplicación, se ha implementado la importación y exportación de censos en un fichero CSV. Para ello, se han implementado una serie de funciones en `views.py` y una serie de plantillas en el directorio templates. Esta mejora ha sido implementada por [Juan Carlos Utrilla](https://github.com/UtrillaJC) y las vistas fueron rediseñadas por [Jesús Ortiz](https://github.com/Iriabow).

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51086804-30c95e00-174b-11e9-8033-99572deec42d.png">
</p>

  <p align="center">
  <img width="70%" heigth="70%" src="https://user-images.githubusercontent.com/9322398/51086853-c1a03980-174b-11e9-8e6b-c4b3add10cdc.png">
</p>

- **Script de gestión de Docker**: para mejorar la gestión de los contenedores de docker, se ha desarrollado el script `dockerManager.sh` basado en Bash Scripting que simplifica el proceso en gran medida. Esta mejora ha sido implementada por [Juan Carlos Utrilla](https://github.com/UtrillaJC) y testeada por [Jesús Ortiz](https://github.com/Iriabow). 

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51086698-15118800-174a-11e9-8e87-306abfe8b447.png">
</p>

- **Internacionalización del censo en varios idiomas: español, inglés y catalán**: esta mejora ha sido implementada por [Jesús Ortiz](https://github.com/Iriabow) en colaboración con el resto de subgrupos a partir de las [librerías de internacionalización de Django](https://docs.djangoproject.com/es/2.1/topics/i18n/translation/).

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51087178-c830b000-174f-11e9-9dea-7511f2a52bc8.png">
</p>

- **Mejorado frontend del censo**: para ello se ha utilizado el framework [materialize](https://materializecss.com/) acordado con el resto de grupos de Decide-Ganimedes. Esta mejora ha sido implementada por [Marta Ramírez](https://github.com/chainwarden16), [Jesús Ortiz](https://github.com/Iriabow) y [David Romero](https://github.com/davidromesp).

- **Correcciones del Dockerfile principal**: han sido corregidas por [Juan Carlos Utrilla](https://github.com/UtrillaJC) y [Jesús Ortiz](https://github.com/Iriabow) con ayuda del script implementado.

## Planificación del proyecto
En este apartado indicaremos las tareas realizadas por cada miembro del grupo durante el desarrollo del proyecto, en la que especificaremos para cada Milestone las tareas realizadas por cada uno. Cada tarea contendrá un título, un tiempo estimado(**TE**), el tiempo real dedicado(**TR**) y una breve descripción de la misma:


 ### M1

** Tareas realizadas por Juan Carlos Utrilla: **
 * **Estudio del despliegue con Docker #16**, TE: 2h, TR: 2h
 * **Desarrollo de script de docker - versión 1.0 #16**, TE: 5h, TR: 9h
   **Descripción**: se ha tardado más de la cuenta debido a problemas de configuración con el equipo y aprendizaje del lenguaje de Scripting Bash.
 * **Despliegue de Docker en local #16**, TE: 2h, TR: 2h 
   **Descripción**: con mi compañero Jesús, hemos configurado docker para que el despliegue se haga desde local. 
 * **Tutoría con Antonio Resinas #16**, TE: 45m, TR: 45m
   **Descripción**: me ha servido para mejorar la comprensión del funcionamiento de Docker.

**Tareas realizadas por Marta Ramírez:**

* Configuración de Django en mi máquina virtual. Tiempo estimado: 30 minutos. Tiempo real: 30 minutos. 

Instalé todos los componentes y ejecuté los comandos indicados en el README del proyecto. Se instaló cada componente satisfactoriamente, aunque mi versión de la máquina virtual no me permitía instalar el mismo IDE que mis compañeros, así que opté por usar el editor de texto SublimeText.

* Despliegue del proyecto. Tiempo estimado: 5 mintuos. Tiempo real: 2 horas.

Tuve algunos problemas a la hora de arrancar el servidor, puesto que necesité editar las URLs y algunos archivos. Posteriormente, cuando logré arrancarlo, no podía acceder al panel de administración a pesar de haber creado varios superusuarios. Tras investigar las causas en Internet y probar varias opciones, descubrí que el problema era el método para la construcción del superusuario en sí. Se dan dos opciones para hacerlo, pero el único que me permitió crear un superusuario válido era mediante ./manage.py createsuperuser. Con esto, logré loguearme.

* Lectura de tutoriales de Django. Tiempo estimado: 1 hora. Tiempo real: 1 hora.

Leí la documentación oficial de Django para empezar a entrar en contacto con el Framework, aunque me costó entender el funcionamiento del mismo.

* Primer contacto con la aplicación. Tiempo estimado: 1 hora. Tiempo real: 2 horas.

Probé a meter una pequeña modificación en la vista para crear un censo, que consistía en mostrar un select desplegable con las IDs de los voting en lugar de un campo de inserción numérico. Mi idea era lograr mostrar el nombre de las votaciones, pero no logré conseguirlo.

* Preparación del M1. Tiempo estimado: 1 hora. Tiempo real: 1 hora.

El equipo se reunió para preparar y responder el formulario del M1 y asegurarse de que estaba todo listo para el mismo.

* Reparto de tareas y creación de primeros issues #1 #2 #3 #4. Tiempo estimado: 10 minutos. Tiempo real: 15 minutos.

Cada miembro escogió una serie de mejoras basadas en la recomendaciones de mejora de Wadobo. Yo me quedé con el frontend de la aplicación.

**Tareas realizadas por David Romero:

* Familiarización y despligue de la aplicación con docker en Windows 10, TE: 4h, TR: 5h.
**Descripción:** Instalación de docker for windows, aprendizaje de comandos y funcionamiento, corrección de errores y configuración del mismo.

* Familiarización con los comandos de git, clonación del proyecto decide, TE: 2h, TR: 3h.

* Preparación del Milestone 1, TE: 3h, TR: 3h.
**Descripción**: Preparar la plantilla del Milestone 1, decidiendo las tareas que realizaré, y reunión con el grupo de trabajo para la elaboración de la misma.

 ### M2

** Tareas realizadas por Juan Carlos Utrilla:**

* **Testing de base de datos en local**, TE:30m, TR:20m
   **Descripción**: por motivos de compatibilidad, en el entorno de desarrrollo voy a utililar sqlLite3.
 * **Configuración de Heroku**, TE: 2h, TR: 7h
   **Descripción**: con mi compañero Jesús, hemos intentado automatizar el despliegue en Heroku, pero no lo hemos conseguido por fallos en el localsettings.py.
 * **Correcciones de la rama principal**, TE:1h, TR: 3h
   **Descripción**: debido a que el resto de grupo no usaban bien los Pull Request, tuvimos que reunirnos 3 grupos para solventar varios errores cometidos a la hora de subir los cambios.

** Tareas realizadas por Marta Ramírez:**

* Toma de decisión del framework a usar para mejorar el aspecto visual de la página. Tiempo estimado: 2 horas. Tiempo real: 3 horas.

Para trabajar todos los módulos con algunos aspectos en común, se tomó a un miembro de cada módulo de Decide-Ganímedes y se debatió qué framework usar, el tipo de fuente y los colores que usaría la página. Se optó por Materializecss, un framework responsive que podía integrarse fácilmente con Django.

* Lectura de documentación oficial de Django. Tiempo estimado: 2 horas. Tiempo real: 2 horas.

Leí acerca del funcionamiento de las templates y cómo poder aplicarlas. No obstante, me costaba entenderlo al principio hasta que un compañero de equipo me hizo más claro el funcionamiento del sistema.

* Lectura de la documentación de Materialize. Tiempo estimado: 1 hora. Tiempo real: 1 hora y media.

* Implementación de una template de prueba. Tiempo estimado: 1 hora. Tiempo real: 6 horas.

Decidí hacer pruebas para familiarizarme con las templates y el framework Django. Tardé mucho en conseguir los resultados que deseaba por comprender del todo cómo funcionaba el framework, pero con el tiempo aprendí a llamar a una template y adaptar Materialize a la plantilla.

* Primera versión de la template de listado de censos #4. Tiempo estimado: 1 hora. Tiempo real: 1 hora.

Se preparó un prototipo de la vista de listado de censos para el Milestone 2. Esta mostraba los censos por el ID de la votación, un botón para mostrar sus votantes (representados también por su ID dentro de la base de datos) y unos botones no funcionales para editar y borrar los censos.

* Preparación del Milestone 2. Tiempo estimado: 30 minutos. Tiempo real: 35 minutos.

El equipo volvió a reunirse para tener listo cuanto pudiéramos de los requisitos del M2, así como anotar preguntas para hacerle al tutor sobre el último milestone.

**Tareas realizadas por David Romero**:

* Despliegue de la aplicación en local,instalación de Pycharm professional, TE: 5h, TR: 5h.
**Descripción**: Para realizar cambios a nivel local, he creado un entorno de desarrollo en Pycharm, con base de datos sqlite3, que me permitirá desplegar la aplicación sin tener que desplegar con Docker, agilizando el testing de las funcionalidades futuras. 

* Familiarización con la aplicación web y con Django, TE: 5h, TR: 7h.
**Descripción**: Antes de realizar cambios, era importante entender cómo funciona la aplicación, y cómo funciona Django, ya que el modelo que utiliza es distinto a otros vistos en otras asignaturas.

* Implementación de la funcionalidad addAllRegistered, TE: 4h, TR:8h.
**Descripción**: Con esta nueva funcionalidad, se podrá añadir a todos los usuarios registrados al censo de una votación pulsando un sólo botón. &nbsp;
**Incidencia de estimación de tiempo**: Al ser la primera funcionalidad que implementábamos, me llevó bastante tiempo el entendimiento y creación de esta función que se encuentra en views.py, y hay que referenciarlo a una url. Se incluye además el testeado en la web de dicha funcionalidad.

* Preparación de la plantilla del Milestone 2, TE: 2h, TR: 3h.
**Descripción**: Lectura de la plantilla del Milestone 2 y respuesta de las cuestiones requeridas.
### M3

** Tareas realizadas por Juan Carlos Utrilla:**

* **Integración con los cambios de decide-ganimedes**, TE: 1h, TR: 1h
   **Descripción**: debido a los errores cometidos en la gestión de la rama principal, hemos integrado todos los cambios y corregido diversos problemas de integración.
 * **Revisión de la interfaz de usuario de la rama Marta #18 #21 #22 #23 #25**, TE: 2h, TR: 2.50h
   **Descripción**: revisión de toda la rama de Marta, redactados en los varios issues.
 * **Corrección de plantillas de la rama Marta**, TE: 1h, TR: 1h
   **Descripción**: debido a las últimas correcciones que indiqué a mis compañeros, he colaborado con Marta en la corrección del listado de censos para que sea más intuitivo.
 * **Implementación de Importar censo #1**, TE: 1h, TR: 1.5h
 * **Implementación de Exportar censo #2**, TE: 2h, TR: 2h
 * **Implementación de addCustomCensus #14**, TE: 4h, TR: 6h 
   **Descripción**: se ha tardado más de la cuenta debido a la falta de experiencia en Django.
 * **Ayuda con el equipo de autenticación con Docker #26**, TE: 1h, TR: 1h
   **Descripción**: he colaborado para la resolución de un error del fichero docker-compose.yml.

** Tareas realizadas por Marta Ramírez:**

* Lectura de documentación de plantillas de Django en la página oficial y buscar información en Internet. Tiempo estimado: 1 hora. Tiempo real: 1 hora y media.

* Lectura de la documentación de Materialize. Tiempo estimado: 30 minutos. Tiempo real: 30 minutos.

Releí algunas secciones para revisar la implementación de botones, tablas y otros elementos básicos que usaría posteriormente para las vistas.

* Búsqueda de soluciones a problemas que me surgieron durante el desarrollo. Tiempo estimado: 4 horas. Tiempo real: 4 horas.

Tanto si eran problemas con las plantillas como con el código en sí, necesité buscar información acerca de los errores que me surgían, así como de algunos inconvenientes que presenta Materialize. Por ejemplo, busqué información acerca de como editar el formato por defecto que se muestra al usuario al seleccionar un día del mes usando Datepicker, o la distribución de las columnas que componen cada bloque div.

* Implementación de la vista de listado de censos definitiva #4. Tiempo estimado: 6 horas. Tiempo real: 7 horas

Durante el desarrollo de la template, se hizo necesario crear pequeños fragmentos de código para darle soporte a la funcionalidad. Cuando terminé la primera versión, se hizo necesario el hacer cambios para hacer más comprensible la interfaz y los datos que se mostraban. Ejemplos de ello fueron: listar los censos por el nombre de su votación, mostrar el email del usuario como enlace a una vista con la lista de todos los censados a una votación, añadir una vista para exportar censos dentro de archivos csv y la funcionalidad necesaria para soportar la edición y borrado de censos. Puesto que hubo varias iteraciones, se tuvo que redistribuir la botonería de la página y editar el código tras esta.

* Implementación de vista de edición de censos #4. Tiempo estimado: 3 horas. Tiempo real: 3 horas.

Se necesitó escribir una función en views.py que permitiera editar un censo, pero que en lugar de mostrar los IDs de los votantes y los IDs de las votaciones, se crearan dos desplegables con los nombres de dichos elementos, dando así un identificador mucho más claro para los usuarios.

* Implemnetación plantilla de la vista de borrado de censos #4. Tiempo estimado: 3 horas. Tiempo real: 3 horas.

* Implementación de plantilla de la vista para importar censos #23. Tiempo estimado: 1 hora. Tiempo real: 1 hora.

* Implementación la plantilla de la vista para crear censos con filtros simples #21. Tiempo estimado: 3 horas. Tiempo real: 3 horas.

* Creación de la plantilla para la vista de exportar censos #22. Tiempo estimado: 1 hora. Tiempo real: 1 hora.

Al final esta vista se eliminó, pues no se veía la necesidad de usar una vista para un botón cuya única función era dejar descargar un archivo con los censos guardados en la base de datos.

* Diseño de plantilla para la vista de creación de censos con filtros personalizados. Tiempo estimado: 3 horas. Tiempo real: 3 horas.

* Diseño de plantilla para la vista de visualización de votantes de un censo #18. Tiempo estimado: 3 horas. Tiempo real: 4 horas.

* Ajuste de CSS de las distintas vistas #4. Tiempo estimado: 2 horas. Tiempo real: 2 horas y media.

Los elementos de la página usaban el framework Materialize, pero estaban descentrados, o se veían demasiado grandes. Es por ello que necesité reajustar el aspecto visual de la página y recolocar todos los elementos y sus tamaños.

* Testing de la aplicación. Tiempo estimado: 1 hora. Tiempo real: 1 hora.

Probé a crear censos mediante filtros, tanto con los simples como con los personalizados; a editarlos y borrarlos, así como a visualizar los votantes de algunos censos que había cambiado; y exportar e importar censos mediante archivos csv.

**Tareas realizadas por David Romero**:
* Errores personalizados en la funcionalidad addAllRegistered #6 #10, #9. TE:3h, TR: 5h.
**Descripción**: Entendimiento del funcionamiento de los mensajes de error y visualización correcta en la aplicación.
* Implementación de la funcionalidad addAllInCity #11, #10, #9 TE: 3h, TR: 3h.
**Descripción**: Esta funcionalidad permitirá añadir a todos los usuarios de una misma ciudad al censo de una votación de forma automática. Incluye el testing del mismo en la aplicación, uso de restricciones y mensajes personalizados.
* Implementación de la funcionalidad addAllBySex #12, #10, 9# TE: 3h, TR: 3h.
**Descripción:** Esta funcionalidad permitirá añadir a todos los usuarios de un mismo sexo al censo de una votación de forma automática. Incluye el testing del mismo en la aplicación. Incluye el testing del mismo en la aplicación, uso de restricciones y mensajes personalizados.
* Realización de los tests de JUnit de las funcionalidades anteriores #13, TE: 8h, TR: 12h.
**Descripción:** La familiarización y entendimiento de los mismos me ha llevado una buena parte del tiempo dedicado. En el archivo test.py, se han añadido 1 test positivo y dos negativos para las funcionalidades addAllRegistered, addAllInCity.
* Subida de los cambios a git y solución de conflictos, TE: 1h, TR:3h.
**Descripción**: Una vez subido los cambios y solucionados los conflictos en mi rama, los subí a nuestra rama master. Por motivos ajenos a nuestro grupo, tuve que revertir mis cambios a una versión anterior y volver a subir los cambios.
* Gestión de Github, TE:4h, TR: 4h, gestión de incidencias, gestión del tablero Kanban, elaboración de tareas realizadas.

## Entorno de desarrollo

En Decide-Ganimedes-Censo hemos elegido dos entornos de desarrollo dependiendo de la experiencia de cada miembro: 
 - [PyCharm Professional  2018.3](https://www.jetbrains.com/pycharm/download/download-thanks.html) (con licencia de la Universidad de Sevilla).
 - [Sublime Text 3.1.1](https://www.sublimetext.com/3) (Unregistered version)
 - [Docker 18.06.1-ce](https://www.docker.com/)

La configuración de cada entorno de desarrollo depende del sistema operativo que se haya utilizado. La lista de sistemas operativos utilizados junto al entorno de desarrollo utilizado se detallan a continuación:

   | Miembro | Sistema operativo utilizado | Entorno de desarrollo |
   | --- | --- | --- | 
   | [Ortiz Calleja, Jesús](https://github.com/Iriabow) | Manjaro 18.0.2 (enlace de descarga no disponible) | [PyCharm Professional  2018.3](https://www.jetbrains.com/pycharm/download/download-thanks.html) |
   | [Ramírez González, Marta](https://github.com/chainwarden16) | [Máquina virtual Lubuntu 18.04 Bionic Beaver [x64] de OSBoxes](https://sourceforge.net/projects/osboxes/files/v/vb/33-Lb--t/18.04.1/184164.7z/download) | [Sublime Text 3.1.1](https://www.sublimetext.com/3) |
   | [Romero Esparraga, David](https://github.com/davidromesp) | [Windows 10](https://software-download.microsoft.com/pr/Win10_1809Oct_Spanish_x64.iso?t=584f85d8-5dd8-46ff-9ce0-55ecdfcf1554&e=1547206623&h=8f861b3773ee936dde8e5605c01c51c1) | [PyCharm Professional  2018.3](https://www.jetbrains.com/pycharm/download/download-thanks.html) |
   | [Utrilla Martín, Juan Carlos](https://github.com/UtrillaJC) | [Ubuntu 18.04 Bionic Beaver [x64]](http://releases.ubuntu.com/18.04/ubuntu-18.04.1-desktop-amd64.iso) | [PyCharm Professional  2018.3](https://www.jetbrains.com/pycharm/download/download-thanks.html) |
   | Todos | Contenedores de Docker | [Docker 18.06.1-ce](https://www.docker.com/) |


***

### Instalación de PyCharm Professional 2018.3

#### Descarga de licencia de la Universidad de Sevilla

- **Paso 1**: rellenamos los datos de [este formulario](https://www.jetbrains.com/shop/eform/students) utilizando el correo de la Universidad de Sevilla para obtener nuestra licencia. 

   ![image](https://user-images.githubusercontent.com/9322398/50969949-438c2a80-14e0-11e9-9840-f33c7560cd12.png)

- **Paso 2**: confirmamos la petición envíada por JetBrains redirigiendo a un documento de subscripción.

   ![image](https://user-images.githubusercontent.com/9322398/50970113-cc0acb00-14e0-11e9-8ebb-33940192c16d.png)

- **Paso 3**: aceptamos el documento de subscripción

   ![image](https://user-images.githubusercontent.com/9322398/50970322-63701e00-14e1-11e9-930e-e908a0e37e54.png)

- **Paso 4**: si todo ha salido bien, nos aparecerá un mensaje de aprobación de la solicitud. Acto seguido nos logueamos en la cuenta de JetBrains.

   ![image](https://user-images.githubusercontent.com/9322398/50970482-c661b500-14e1-11e9-856d-74101dea470c.png)

- **Paso 5**: nos aparecerá la licencia disponible y lista para descargar haciendo clic en **Download activation code**.

![image](https://user-images.githubusercontent.com/9322398/50970745-8fd86a00-14e2-11e9-96c6-bc1e099125a1.png)

#### Añadiendo la licencia de a Pycharm Professional

- **Paso 1**: copiamos el contenido de la licencia de PyCharm.

    ![image](https://user-images.githubusercontent.com/9322398/50971248-d5e1fd80-14e3-11e9-800d-12b4d3d7dd31.png)

- **Paso 2**: pegaremos la licencia abriendo el entorno de desarrollo en Help > Register > Activation code

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/50971577-9c5dc200-14e4-11e9-9bb4-abff98f6ab56.png">
</p>


#### Instalación de PyCharm Professional 18.04 sobre Ubuntu 18.04 Bionic Beaver [x64]: 

- **Paso 1**: Para evitar problemas con las dependencias del sistema operativo se ha optado por instalar como paquete snap. Podemos hacer de [dos formas](https://snapcraft.io/pycharm-professional):

  * Usando la tienda de Software de Ubuntu:

    ![image](https://user-images.githubusercontent.com/9322398/50967594-d32ddb00-14d8-11e9-833a-2b9fa96fa2e0.png)

   * Mediante interfaz de comandos: 

         sudo snap install pycharm-professional --classic
 
#### Instalación de PyCharm Professional sobre Manjaro 18.0.2 [x64]:

- **Paso 1**: ...

- **Paso 2**: ...

  [ESTO DEBE AÑADIRLO JESUS]

#### Instalación de Pycharm Professional sobre Windows 10:
Una vez descargado el archivo de instalación de Pycharm Professional de su página oficial, lo ejecutamos y seguimos los siguientes pasos:

- **Paso 1**:  hacemos click en _Next_ para continuar con la instalación:

  <p align="center">
  <img src="https://user-images.githubusercontent.com/32366797/51077245-f0fb6b80-16a3-11e9-9e23-f65f6dc1931f.PNG">
</p>

- **Paso 2**:  en el caso de tener PyCharm ya instalado, nos aparecerá la siguiente ventana, por si queremos desinstalar la versión que tenemos ya instalada:

  <p align="center">
  <img src="https://user-images.githubusercontent.com/32366797/51077248-01134b00-16a4-11e9-9e49-ade75e20c02d.PNG">
</p>

- **Paso 3**: elegimos la carpeta donde queremos instalar PyCharm y hacemos click en _Next_:

  <p align="center">
  <img src="https://user-images.githubusercontent.com/32366797/51077249-01abe180-16a4-11e9-9c75-d75bea528ece.PNG">
</p>

- **Paso 4**: nos aparecerá una ventana de opciones de instalación, en la que podremos añadir enlaces directos, añadir PATHS, etc. Pulsamos en _Next_ para continuar:

  <p align="center">
  <img src="https://user-images.githubusercontent.com/32366797/51077250-040e3b80-16a4-11e9-8d1e-97ec2541bd5b.PNG">
</p>

- **Paso 5**: Ahora escogemos la carpeta donde instalaremos JetBrains, donde PyCharm irá dentro, y hacemos click en _Install_:

  <p align="center">
  <img src="https://user-images.githubusercontent.com/32366797/51077251-053f6880-16a4-11e9-950c-739f9cdd7349.PNG">
</p>

- **Paso 6**: esperamos que la instalación se complete:

  <p align="center">
  <img src="https://user-images.githubusercontent.com/32366797/51077252-06709580-16a4-11e9-85f2-b21cc8b2ffef.PNG">
</p>

- **Paso 7**: Ya tenemos Pycharm instalado, podemos ejecutar PyCharm automáticamente marcando _Run PyCharm_ y haciendo click en _Finish_:

  <p align="center">
  <img src="https://user-images.githubusercontent.com/32366797/51077253-07a1c280-16a4-11e9-882d-81c4e9f857b3.PNG">
</p>


### Instalación de Sublime Text 3.1.1

Para ello, realizaremos los siguientes pasos

- **Paso 1**: Una vez abierta la terminal, instalar la clave GPG de Sublime Text con el siguiente comando.

         wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | sudo apt-key add -

- **Paso 2**: Añadir el repositorio apt donde se localiza el paquete de Sublime Text.

         echo "deb https://download.sublimetext.com/ apt/stable/" | sudo tee /etc/apt/sources.list.d/sublime-text.list

- **Paso 3**: Realizar una actualización de los paquetes del manager e instalar Sublime Text.

         sudo apt-get update
         sudo apt-get install sublime-text

***

### Clonando el repositorio de proyecto

- **Paso 1**: copiamos la [URL del repositorio](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo.git) haciendo clic sobre el botón _Clone or Download_.

    ![image](https://user-images.githubusercontent.com/9322398/50982833-5a417a00-14fe-11e9-98a4-89222e4b0087.png)

- **Paso 2**: desde la terminal de comandos y desde la ubicación de nuestro PC donde queremos clonar el proyecto ejecutaremos el siguiente comando.

      git clone https://github.com/decide-ganimedes-censo/decide-ganimedes-censo.git

    ![image](https://user-images.githubusercontent.com/9322398/50983402-b527a100-14ff-11e9-8557-2727e338bad9.png)

***

### Configuración de las dependencias


**Virtualenv** es una herramienta para usar entornos virtuales. Con ellos podemos mantener los paquetes de nuestros proyectos agrupados y separados de los paquetes de otros proyectos. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/50980696-a0480f00-14f9-11e9-91c1-ca90f0fa0780.png">
</p>

**Nota 1**: En Ubuntu 18.04 Bionic Beaver [x64] funciona con Python 2.7 por defecto.

**Nota 2**: para la instalación de virtualenv utilizamos el gestor de paquetes pip que suele venir incluido con la instalación de Python. El repositorio principal que usa pip para encontrar paquetes de código abierto es 
[Python Package Index (PyPI)](https://pypi.org/).
- **Paso 1**: instalamos virtualenv mediante el gestor de paquetes pip utilizando el comando: 

         pip install virtualenv
 
  **Importante**: no importa que la versión de python que utilicemos en pip en Ubuntu sea 2.7, ya que, cuando creemos un nuevo entorno virtual, podremos instalar la versión de Python que necesitemos. 

- **Paso 2**: creamos el entorno virtual sobre la carpeta de proyecto **decide-ganimedes-censo** de nombre env y la versión de Python que necesitemos.
        
        virtualenv ./env --python=python3.6              # Crea un entorno virtual con python 3.6
        source ./env/bin/activate                        # Inicia el entorno virtual de trabajo

- **Paso 3**: (dentro del entorno virtual) normalmente en los proyectos Python se crea un fichero de nombre requirements.txt en el que se incluyen todas las dependencias del proyecto con sus respectivas versiones si fuese necesario.

        pip install -r requirements.txt 

- **Paso 4**: (dentro del entorno virtual) si todo se ha realizado correctamente podemos verificar que las dependencias se han instalado ejecutando el siguiente comando:

        pip list

  Podremos verificar que el proyecto se ha lanzado desde http://localhost:8000/ y nos aparecerá un mensaje de que todo ha ido correctamente. 


***

### Abriendo el proyecto con PyCharm

- **Paso 1**: abrimos PyCharm y seleccionamos la opción Open para abrir el directorio de proyecto: 
<p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/50986321-d049df00-1506-11e9-80f6-c3325e4f0f9e.png"/>
<p>

- **Paso 2**: seleccionamos el directorio decide dentro del directorio de proyecto decide-ganimedes-censo. Al hacer clic sobre OK ya podremos trabajar con nuestro código en PyCharm.
<p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/50986451-29b20e00-1507-11e9-8b7e-9992ca296aab.png"/>
</p>


***

### Seleccionando el interprete de Python en PyCharm 

Pueden ocurrir dos cosas la primera vez que iniciamos un proyecto en Python: o bien no hay interprete de Python en el entorno de desarrollo o bien detecta automáticamente el intérprete de Python que hay instalado en el sistema operativo. 

En nuestro caso, mediante virtualenv hemos creado un entorno virtual e instalado una serie de dependencias en él. Solamente nos falta indicar a PyCharm que trabaje con dicho entorno virtual. Para ello realizaremos los siguientes pasos:

- **Paso 1**: con PyCharm abierto, hacemos clic en el menú File > Settings en el que se desplegará una pantalla y buscamos Project Interpreter:

  ![image](https://user-images.githubusercontent.com/9322398/50987268-71d23000-1509-11e9-96dd-944c58927a52.png)

  **Nota**: si nos fijamos en la imagen, PyCharm está trabajando con el interprete instalado en el sistema operativo.

- **Paso 2**: hacemos clic en la rueda de Project Interpreter > Add y añadimos el entorno virtual recien creado y hacemos clic en OK.

  ![image](https://user-images.githubusercontent.com/9322398/51075256-6b6ac200-1689-11e9-8bc7-9956f88a4cef.png)

- **Paso 3**: si todo ha salido correctamente, aparecerán todas las dependencias instaladas en el interprete.

  ![image](https://user-images.githubusercontent.com/9322398/51075284-be447980-1689-11e9-8231-6c11665d7846.png)

***

### Configuración del proyecto en Django 

Debemos indicar a PyCharm los ficheros de configuración de Django para poder trabajar con él. Para ello, seguiremos los siguientes pasos:

- **Paso 1**: Seleccionamos File > Settings, desplegándose una ventana. Y hacemos clic en Languages & Frameworks > Schemas & DTDs > Django. Configuramos el proyecto con los siguientes datos.

  ![image](https://user-images.githubusercontent.com/9322398/51075094-57be5c00-1687-11e9-8512-675d7b651e9d.png)

***

### Configurando la base de datos

Podemos escoger entre dos sistemas de gestión de base de datos (SGDB) para el entorno de desarrollo: PostgreSQL y SQLite3. 

#### Configurando PostgreSQL 

Para configurar la base de datos correctamente realizaremos los siguientes pasos:

- **Paso 1**: en Windows 10 podemos descargarlo desde [aquí](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads). Si en Ubuntu 18.04 Bionic Beaver [x64] no está instalado ejecutamos el siguiente comando:
      
        sudo apt-get install postgresql -y

- **Paso 2**: desde terminal accedemos a PostgreSQL para crear la base de datos:

        sudo su - postgres                                   # Accedemos a PostgreSQL
        psql -c "create user decide with password 'decide'"  # Creamos el usuario 'decide' y contraseña 'decide'
        psql -c "create database decide owner decide"        # Creamos db 'decide' con el propietario 'decide'

  **Nota**: para salir de la interfaz de PostgreSQL escribiremos `exit`. Para más información sobre cómo utilizar PostgreSQL consulte los siguientes enlaces: [enlace 1](https://apuntes-snicoper.readthedocs.io/es/latest/programacion/postgresql/comandos_consola_psql.html), [enlace 2](https://www.linuxito.com/programacion/337-como-listar-tablas-y-bases-de-datos-en-postgres).

- **Paso 3**: renombramos el fichero decide-ganimedes-censo/decide/**local_settings.example.py** a **local_settings.py**. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51067974-b2b86a80-1617-11e9-820f-75218f9cd72d.png">
</p>

- **Paso 4**: eliminamos del fichero local_settings.py la constante INSTALLED_APPS y modificamos la constante DATABASES con los siguientes datos:

        DATABASES = {
            'default': {
                'ENGINE': 'django.db.backends.postgresql',
                'NAME': 'decide',
                'USER': 'decide',
                'HOST': 'localhost',
                'PORT': '5432',
                'PASSWORD': 'decide'
            }
        }

- **Paso 5**: los _migrations_ (migraciones) son la manera de propagar los cambios que hacemos en los modelos (añadir un campo, borrar un modelo, etc) en el esquema de base de datos. Está diseñado para ser lo más automático posible. Debemos pensar en las migraciones como un sistema de control de versiones para el esquema de base de datos. Para más información consulte los siguientes enlaces: [enlace 1](https://docs.djangoproject.com/es/2.1/topics/migrations/), [enlace 2](https://realpython.com/django-migrations-a-primer/).

  Realizamos la primera migración para preparar la base de datos que utilicemos:

       python manage.py migrate           # Desde decide-ganimedes-censo/decide

  Si todo ha salido correctamente, se habrán creado las tablas en la base de datos:

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51068396-97e8f480-161d-11e9-8869-0637cd659196.png">
</p>

#### Configurando SQLite3

El proyecto viene ya configurado para funcionar con SQLite3, por lo que no tendremos que configurar nada.

- **Paso 1**: los _migrations_ (migraciones) son la manera de propagar los cambios que hacemos en los modelos (añadir un campo, borrar un modelo, etc) en el esquema de base de datos. Está diseñado para ser lo más automático posible. Debemos pensar en las migraciones como un sistema de control de versiones para el esquema de base de datos. Para más información consulte los siguientes enlaces: [enlace 1](https://docs.djangoproject.com/es/2.1/topics/migrations/), [enlace 2](https://realpython.com/django-migrations-a-primer/).

  Tan solo tendremos que realizar la primera migración para preparar la base de datos que utilicemos:

       python manage.py migrate           # Desde decide-ganimedes-censo/decide


  Si todo ha salido correctamente, se habrán creado una base de datos en el proyecto con el nombre `db.sqlite3`. El fichero de configuración en el que se basa es `decide-ganimedes-censo/decide/decide/settings.py`. 

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51068507-86085100-161f-11e9-8a02-3f62c73dac59.png">
</p>

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51068670-ca94ec00-1621-11e9-962e-cce9e7834418.png">
</p>

***

### Preparando la configuración de ejecución/depuración (Run/Debug)

Si no estuviésemos usando PyCharm, podemos iniciar un servidor web de desarrollo ligero en la máquina local ejecutándose en la dirección IP 127.0.0.1 (localhost) y puerto 8000 simplemente utilizando el siguiente comando:

       python manage.py runserver     # El fichero es decide-ganimedes-censo/decide/manage.py

Afortunadamente, podemos configurar PyCharm para integrar el despliegue en local desde su interfaz gráfica, además de facilitarnos un entorno de depuración muy visual que se integra perfectamente en Django (permitiéndonos hasta depurar plantillas). Para más información consulte los siguientes enlaces: [enlace 1](https://blog.jetbrains.com/pycharm/2017/08/develop-django-under-the-debugger/), [enlace 2](https://docs.djangoproject.com/es/2.1/ref/django-admin/#runserver). 

Para ello, realizaremos los siguientes pasos:

- **Paso 1**: hacemos clic en _Add Configurations_.  

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51074474-fe9efa00-167f-11e9-9b68-078cb40235ed.png">
</p>

- **Paso 2**: pulsamos el botón + > Django server

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51074647-c39dc600-1681-11e9-9559-d86fe6c583f3.png">
</p>

- **Paso 3**: rellenamos el formulario con la configuración que nos interese. Por ejemplo, podremos incluso indicar que la URL de inicio sea http://localhost:8000/admin. Una vez finalizado, hacemos clic en  OK.

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51074690-31e28880-1682-11e9-834a-d1d1986fc390.png">
</p>

- **Paso 4**: si todo se ha realizado correctamente ya podemos lanzar el servidor normalmente o en modo de depuración.

  ![image](https://user-images.githubusercontent.com/9322398/51074920-45432300-1685-11e9-919f-5682068fde8e.png)


***

### Despliegue con Docker

Debido a que al comienzo de la asignatura tuvimos problemas a la hora de utilizar las distintas herramientas del entorno de desarrollo, decidimos utilizar la opción de Docker ya integrada con el proyecto.

Para simplificar el despliegue de los contenedores de Docker utilizamos la herramienta [docker-compose](https://docs.docker.com/compose/). Esto junto con las modificaciones del Dockerfile y el script dockerManager.sh nos ha permitido mejorar su gestión y automatización. 

#### Desplegando la aplicación

Para el despliegue de la aplicación podemos hacerlo de dos formas distintas:

- **Opción 1**: ejecutando el siguiente comando en el directorio **decide-ganimedes-censo/docker**:

       docker-compose up -d      # En Linux debemos ejecutarlo como superusuario

- **Opción 2**: utilizando el script `dockerManager.sh` y el demonio de Docker ACTIVO, seleccionamos la opción 3 (Encender contenedores con docker-compose). Si las imágenes no han sido compiladas previamente, docker-compose las compilará. 

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51088906-e43f4c00-1765-11e9-8724-56c387ada549.png">
</p>

#### Listando los contenedores 

Para listar todos los contenedores desplegados utilizaremos los siguientes comandos:

- **Opción 1**: ejecutando el siguiente comando en el directorio decide-ganimedes-censo/docker:

       docker container list --all

- **Opción 2**: utilizando el script `dockerManager.sh` y el demonio de Docker ACTIVO, seleccionamos la opción 1 (Listar imágenes, contenedores, volúmenes y redes). Además de los contenedores mostrará las imágenes, los volúmenes y las redes.

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51089094-f9b57580-1767-11e9-800b-9cf9547dc6c4.png">
</p>

Si observamos el resultado después de lanzar docker-compose, podemos deducir que despliega los siguientes contenedores:

- **decide_nginx**:  contiene los fichero estáticos.
- **decide_web**: contiene los datos de Django.
- **decide_db** o **postgres**: contiene la base de datos. 

**Nota**: para obtener más información sobre el funcionamiento del script `dockerManager.sh`, consulte el siguiente [enlace](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/blob/master/docker/README.md).  

## Gestión de incidencias

Hemos gestionado las incidencias a través de las issues de Github. Por regla general, cada issue se debe asociar a una tarea concreta (bug, funcionalidad, etc) y se incluye en un [tablero Kanban](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/projects/3), que controla el estado en el que se encuentra cada una. Cada estado se define en una columna del tablero Kanban. 
![issues](https://user-images.githubusercontent.com/19238184/51087848-c8817900-1758-11e9-82ce-82bb26c45b52.png)

A continuación detallamos cada una de ellas:

* **Pendientes de hacer**: se incluyen aquellas tareas (issues) que todavía no han comenzado.
* **En proceso**: se incluyen aquellas tareas que están en desarrollo.
* **En revisión**: se incluyen aquellas tareas en las que su implementación está en proceso de verificación. 
* **Pendiente de subir a master (censo)**: tareas que están pendiente de subir a la rama principal de censo (master).  
* **Pendiente Pull-Request**: tareas que están preparadas para ser subidas al repositorio principal (decide-ganimedes).
* **En decide-ganimedes (master)**: tareas que están subidas al fork principal (decide-ganimedes).

  <p align="center">
  <img src="https://user-images.githubusercontent.com/19238184/51087858-e058fd00-1758-11e9-942e-8a7412bea6ca.png">
  <img src="https://user-images.githubusercontent.com/19238184/51087863-e8b13800-1758-11e9-8e8a-6f1913c92884.png">
</p>

En cuanto al título de cada issue, el grupo Decide-Ganimedes ha establecido que una issue debe ser breve y concisa, pudiendo llevar una descripción opcional que describa el problema con el suficiente detalle como para que alguien ajeno pueda abordarlo.

Las etiquetas utilizadas vienen definidas en [decide-ganimedes](https://github.com/decide-ganimedes/decide-ganimedes/wiki/Documento-del-proyecto#etiquetas-prioridades-y-tipos). 

Si fuera necesario los miembros del equipo comentarán lo que crean necesario en la issue, siendo lo más explicativos y concisos posible, evitando repeticiones y comentarios irrelevantes.

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51088103-fae0a580-175b-11e9-8a80-0d5c12ec6995.png">
  <img src="https://user-images.githubusercontent.com/19238184/51088193-f072db80-175c-11e9-9f48-6c93219fa48e.png">
</p>

En caso de que una issue sea invalida se etiquetará como invalida, duplicada si estuviera duplicada, se cerrará y se sacará del tablero Kanban.
  <p align="center">
  <img src="https://user-images.githubusercontent.com/19238184/51087918-b6540a80-1759-11e9-98e6-e908ce7c80a5.png">
</p>
  <p align="center">
  <img src="https://user-images.githubusercontent.com/19238184/51087918-b6540a80-1759-11e9-98e6-e908ce7c80a5.png">
</p>

El issue se cierra cuando una tarea se incluye en la columna _**En decide-ganimedes (master)**_, cerrándose de forma manual.

Ciertas issues son escaladas al repositorio padre [decide-ganimedes](https://github.com/decide-ganimedes/decide-ganimedes), dichas issues son aquellas que afectan a otros módulos y además respecto a la issues que solo corresponden a censo se engloban varias issues menores en un issue mayor para escalarlas también en el padre para mantener informados a los otros módulos.

**Pregunta**: ¿Qué ocurre si surgen algún problema del tipo bug una vez cerrado un issue? 
**Respuesta**: creamos un issue nuevo y añadimos la etiqueta de error _**bug**_. Para más información, consultar el siguiente [enlace](https://github.com/decide-ganimedes/decide-ganimedes/wiki/Documento-del-proyecto#etiquetas-prioridades-y-tipos).

## Gestión de depuración

### Procedimiento a seguir

#### Origen de los errores

En un sistema de información pueden surgir errores muy variados: error en el código de PyCharm, logs de Travis, Heroku y Docker. A continuación se muestran algunos ejemplos:

  <p align="center">
  <img src="https://user-images.githubusercontent.com/19238184/51089902-9b42c400-1774-11e9-9dd5-60df9e0a6cb8.png">
</p>

  <p align="center">
  Imágen XX: log de error en Travis
</p>

  <p align="center">
  <img src="https://user-images.githubusercontent.com/19238184/51089904-a7c71c80-1774-11e9-8a3c-0cdffed600ff.png">
</p>

  <p align="center">
  Imágen XX: log de error en Heroku
</p>


#### Informando a los distintos miembros del equipo

Independientemente del tipo de error, el comienzo de gestión de un error consiste en crear una issue en GitHub al que le asignamos la etiqueta _Bug_ para informar al resto del subsistema.

Una vez creada, si fuese necesario, comienza la comunicación con el equipo para su resolución, en el que se realizan preguntas de la forma más detallada posible (añadiendo imágenes, enlaces, ...). 

Ahora bien, si un bug afecta a todo el sistema. El coordinador de Decide-Ganimedes-Censo extenderá una issue al repositorio padre haciendo referencia al repositorio hijo tal y como podemos ver en el siguiente ejemplo:

- **Issue del repositorio padre:** clic [aquí](https://github.com/decide-ganimedes/decide-ganimedes/issues/63).
- **Issue del repositorio hijo:** clic [aquí](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/issues/26).

Para más información sobre cómo gestionar un issue, consulte el apartado [gestión de incidencias](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/wiki/Documento-del-proyecto#gesti%C3%B3n-de-incidencias).


## Gestión del código fuente

En los commits, los títulos serán breves y explicativos; deben incluir la referencia a la issue que corresponda y, si necesitamos información, un comentario opcional.

De forma general este proceso se realizará a través de Git. A continuación describimos los procedimentos más utilizados

### Subiendo los cambios al repositorio de GitHub

- **Paso 1**: comprobamos en cual rama nos encontramos y, si fuese necesario, cambiamos de rama.

      git branch
      git checkout rama

- **Paso 2**: añadimos los cambios al _Staging area_ y subimos los cambios.

      git add .
      git commit -m "Funcionalidad x #numeroIssue"

- **Paso 3**: para finalizar, subimos los cambios a GitHub.

      git push

### Bajar los cambios de GitHub al repositorio local

Tan solo tendremos que utilizar el comando `git pull`.

### Gestión de los Pull Request

Para realizar un _Pull Request_ seguiremos las instrucciones de la Wiki Principal a través del siguiente [enlace](https://github.com/decide-ganimedes/decide-ganimedes/wiki/Documento-del-proyecto#plantilla-para-la-realizaci%C3%B3n-de-pull-requests--1-2-3).

Para facilitar la compresión de cómo se actualiza el código tanto el proyecto principal (decide-ganimedes) como en cada subsistema podemos visualizar el siguiente esquema:

  <p align="center">
  <img src="https://raw.githubusercontent.com/Iriabow/pepe/master/rick.jpg">
</p>

Como podemos ver, no es nada recomendable hacer _Pull Request_ desde el proyecto padre a los hijos, pues no tienen sentido a nivel conceptual. Un _Pull Request_ se debe realizarse desde los hijos al padre y actualizando los forks hijos haciendo uso de git como aparece en el esquema. Esto se explica mejor en las [conclusiones](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/wiki/Documento-del-proyecto#conclusiones-y-trabajo-futuro) .

## Gestión de ramas

Las nuevas funcionalidades se realizarán por cada miembro en una rama propia, nombrada con su nombre. Una vez que la funcionalidad esté terminada y revisada, realizaremos merge de la rama master de censo; solucionando los conflictos que pudiera haber; una vez se solucionen dichos conflictos, en local se cambia a la rama master y hacemos merge de la rama local que contiene la funcionalidad. Una vez terminemos, hacemos push al master del repositorio remoto de Decide-Ganimedes-Censo.

En resumen, los cambios realizados en distintas ramas de Decide-Ganimedes-Censo así como la rama master del repositorio padre de [decide-ganimedes](https://github.com/decide-ganimedes/decide-ganimedes), se combinarán en la rama master de censo. No se podrán combinar los cambios entre otras ramas.

Respecto a la forma de traer los cambio de del proyecto común y subirlos se especifica la sección de [Gestión de los Pull Request](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/wiki/Documento-del-proyecto#gesti%C3%B3n-de-los-pull-request).

<p align="center">
  <img src="https://user-images.githubusercontent.com/19238184/51089566-97f90980-176f-11e9-938d-756add2770ad.png">
</p>

Como se indica en el diagrama, cada rama tiene asociado un color. El origen de un commit viene marcado por un color, el flujo horizontal marca los merge, el color de las flechas también indica desde donde se están trayendo los cambios.

## Gestión de construcción e integración continua

La **gestión de construcción e integración continua** está parcialmente automatizada con Travis. La configuración final que hemos utilizado construye la aplicación automaticamente cada vez que hacemos un commit a cualquier rama en el repositorio remoto de Github, eso es así para el subsistema [Decide-Ganimedes-Censo](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo) y el repositorio principal [Decide-Ganimedes](https://github.com/decide-ganimedes/decide-ganimedes).

  <p align="center">
  <img src="https://user-images.githubusercontent.com/19238184/51089865-4e5eed80-1774-11e9-9513-9706441ca784.png">
</p>

  <p align="center">
  <b>Imagen XX</b>: Ejemplo de cómo se ejecuta Travis CI en cada rama del repositorio.
</p>

Una vez construido, ejecuta los test para comprobar que la integración de los cambios se ha realizado correctamente por los distintos usuarios, de esta forma conseguimos potenciar **la razón de ser del testing**: **comprobar de forma constante el correcto de funcionamiento de la aplicación cada vez que hay cambios**.

Travis CI se encarga de forma automática de configurar el sistema operativo y las dependencias del sistema necesarias en su servidor. De forma interna, realiza los siguientes pasos:

- **Paso 1**: se instalan las dependencias de Python indicadas en el fichero [requirements.txt](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/blob/master/requirements.txt)
- **Paso 2**: se configura la base de datos.
- **Paso 3**: se realizan la migraciones de Django.
- **Paso 4**: se ejecutan los test.

Si todo se ha realizado correctamente, se mostrará en verde y si algo sale mal en rojo. A su vez, se pueden consultar más detalles en los logs que Travis proporciona, eso se explica mejor en el apartado de [Gestión de la depuración](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/wiki/Documento-del-proyecto#gesti%C3%B3n-de-depuraci%C3%B3n).

  <p align="center">
  <img src="https://user-images.githubusercontent.com/19238184/51089869-63d41780-1774-11e9-9e15-7df12620544d.png">
</p>

  <p align="center">
  <b>Imagen XX</b>: Caso de éxito en Travis CI para una release.
</p>

  <p align="center">
  <img src="https://user-images.githubusercontent.com/19238184/51089927-e8269a80-1774-11e9-9e7e-3b8a23b82df2.png">
</p>

  <p align="center">
  <b>Imagen XX</b>: Error de Travis CI para una release.
</p>




## Mapa de herramientas

Todas las herramientas que se han utilizado a lo largo de desarrollo del proyecto en Decide-Ganimedes-Censo pueden visualizarse en este siguiente diagrama:

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51078467-923eed80-16b5-11e9-9b85-d22f9e268eb5.png">
</p>

**Git** es el sistema de control de versiones que utilizaremos para controlar el proyecto permitiendo gestionar el ćodigo y los cambios realizados durante el desarrollo, las personas que intervinieron, etc. 

**GitHub** es un servicio de alojamiento de repositorios de software gestionados por el sistema de control de versiones Git que hace posible compartir el código de una manera más fácil ofreciendo servicios adicionales tales como gestor de incidencias, sistema de Releases (mejorando los tags de Git), [tablero Kanban](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/projects/3), etc. 

Además, gracias a que GitHub ofrece integración con otros servicios externos que complementan su funcionalidad, resuelve algunas de sus carencias. Por ejemplo, **GitHub no ofrece integración continua ni despliegue automático** pero gracias a herramientas como **Travis CI** y **Heroku** pueden realizarlo,  automatizando el proceso de testing y despliegue de nuestra aplicación respectivamente. 

  <p align="center">
  <img width="60%" heigth="60%" src="https://user-images.githubusercontent.com/9322398/51079996-a691e300-16d3-11e9-982f-74fcbe75682e.png">
</p>

  <p align="center">
  <b>Fuente</b>: <a href=https://devopsti.wordpress.com/2014/09/26/integracion-continua-ci-entrega-continua-cd-y-despliegue-continuo-cd/"> Integración continua y despliegue continuo </a>
</p>
  
**Travis CI** es un servicio de integración continua distribuido y alojado que se utiliza para crear y probar proyectos de software alojados en GitHub sin coste alguno. Ha sido utilizado para ejecutar los test unitarios, crear las releases del proyecto y "ordenar" a **Heroku** que comience el proceso de despliegue.  

**Heroku** es una infraestructura de tipo [PaaS](https://en.wikipedia.org/wiki/Platform_as_a_service) que nos ofrece una plataforma de desarrollo con la que interactuamos. La idea básica es que los desarrolladores suban sus aplicaciones y que Heroku se encargue de la configuración de forma "automática". Se integra con GitHub a través de un _[webhook](https://developer.github.com/webhooks/)_ y se ejecuta cuando se produce un cambio en una rama especifica (en nuestro caso, la rama [release](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/tree/releases)).

**Docker** es un software de gestión de contenedores que construye (_build_) y despliega nuestro código en local. Aunque por defecto el código se descarga desde Github (a través de una URL en el Dockerfile) no lo hemos utilizado de esta forma. En su lugar, utilizamos el código almacenado en local y para ello se ha modificado el Dockerfile y la ubicación de determinados ficheros. Las modificaciones ya están integradas en el código. 

Otra forma de despliegue en local es utilizando el entorno de desarrollo PyCharm. Para más información sobre este tipo de despliegue, véase el apartado [Entorno de Desarrollo](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/wiki/Documento-del-proyecto#entorno-de-desarrollo). 

## Ejercicio de propuesta de cambio

## Conclusiones y trabajo futuro

### Rama de desarrollo en Git
A la hora de utilizar Git, deberíamos haber creado una rama de desarrollo para fusionar los cambios de las ramas de cada miembro del grupo decide-ganimedes-censo y no combinarlo directamente con master. De esa forma, master estará siempre estable y en la rama de trabajo podremos combinar los cambios de funcionalidades parcialmente implementadas.

### No añadir identificadores de los issues en los mensajes de los commits

Al principio se decidió que para mejorar la gestión de los issues en Docker, se añadiría una referencia de dicho issue en el mensaje de cada commit. Si es para un proyecto que no tiene ningún fork  puede ser una buena solución. El problema viene cuando dichos commits se suben al fork principal, ya que dichos issues hacen referencia al commit hijo y no al commit padre, por lo que al comprobar con qué issue corresponde, solo buscará issues en el fork en el que se encuentre, es decir, si estamos en un fork padre y miramos el issue en el commit, este hará una mala referencia pensando que es un issue del padre y no del hijo.

### Comprendiendo el significado de Pull Request

Cuando hacemos un fork, estamos haciendo una copia de ese repositorio del que sí somos propietarios. Al ser propietarios, podemos realizar cambios y subirlos.

La manera de sugerir al propietario del repositorio que queremos colaborar, es hacer un Pull Request. 

Un Pull Repuest no es más que una solicitud para que el propietario se baje tus cambios (mediante una referencia, generalmente en una rama), y si le cuadran los cambios realizados en el repositorio, el propietario fusiona e incorpora tus cambios en el repositorio principal.

**Aunque no fue nuestro caso, el problema que tuvieron algunos subgrupos de decide-ganimedes fue que al final del 2º Milestone hacían Pull-Request para descargar los datos y commits directamente sobre el fork principal, provocando múltiples errores.**

![Schema](https://raw.githubusercontent.com/Iriabow/pepe/master/rick.jpg)

### Configurar correctamente el usuario e email de Git
A varios de nosotros nos ha ocurrido que por falta de experiencia con la herramienta Git que los commits no aparecían con los autores correctos, provocando que las líneas de código no se contabilizasen de forma adecuada.

![image](https://user-images.githubusercontent.com/9322398/50795887-ff2a4000-12cf-11e9-8ff7-3f2aa59f40d3.png)

#### **Configuración en un sistema Linux (probado en [Ubuntu 18.04 Bionic Beaver [x64]](http://releases.ubuntu.com/18.04/ubuntu-18.04.1-desktop-amd64.iso))**:

Para poder utilizar Git necesitamos especificar el nombre y el correo del autor que ha realizado un cambio. Para ello podemos configurarlos de dos formas distintas:

**Configuración local:** cada repositorio tiene su propia configuración. Para ello utilizaremos los siguientes comandos:

    git config user.name <tuNombre>
    git config user.email <tuEmail@email.com>

Esto genera un fichero en `.../directorioDelProyecto/.git/` de nombre `config` con las preferencias de usuario.

Si queremos borrar cualquiera de los datos añadidos ejecutamos los siguientes comandos sobre el directorio del proyecto:

    git config --unset user.name
    git config --unset user.email

**Configuración global**: la misma configuración para todos los repositorios del sistema. Para ello utilizaremos los siguientes comandos:

    git config --global user.name <tuNombre>
    git config --global user.email <tuEmail@email.com>


Esto genera un fichero en `/home/[usuario]/` de nombre `.gitconfig` con tus preferencias de usuario.


Si queremos borrar cualquiera de los datos añadidos ejecutamos los siguientes comandos:

    git config --global --unset user.name
    git config --global --unset user.email

### Formularios y QuerySet
Hay que tener cuidado a la hora de trabajar con los formularios si necesitamos una serie de atributos. De no utilizarse, provocarán errores a la hora de hacer makemigrations y migrate. Para su correcto funcionamiento debemos usar los siguientes campos:

    ModelChoiceField en lugar de ChoiceField 
    ModelMutipleChoiceField en lugar de MultipleChoiceField.

![image](https://user-images.githubusercontent.com/9322398/50795464-9c847480-12ce-11e9-94a8-b838efbe7bf2.png)


### Versiones de las imágenes utilizadas en docker-compose.yml

Al hacer uso del script generado para realizar el despliegue de docker, se produce un error, el cual nos informa que la base de datos postgreSQL no tiene una versión válida. Pero estos errores no han sido por el script.

![image](https://user-images.githubusercontent.com/9322398/50798518-f12ced00-12d8-11e9-940d-117d023c824e.png)


En determinadas máquinas Linux (no en todas) aparecen errores en el despliegue debido a que el fichero `docker-compose.yml` se descarga determinadas versiones que causan conflictos con el resto de contenedores.

**Sistema operativo de pruebas**: [Ubuntu Bionic Reaver 18.04 [x64]](http://releases.ubuntu.com/18.04/ubuntu-18.04.1-desktop-amd64.iso) 

Desconozco porque ocurre, ya que a mi me pasó y lo solucioné editando el `docker-compose.yml` para que descargase una versión concreta y se solucionó, pero por diversos motivos, tuve que formatear mi equipo y al desplegarlo con la configuración del `docker-compose.yml` por defecto volvió a funcionar. No se si estará relacionado con las dependencias del sistema operativo local. 

#### Visualización de errores de los contenedores:

 * **Opción 1**: mediante el comando sudo docker-compose logs
 * **Opción 2**: opción 7 con el demonio de Docker ACTIVO en el script dockerManager.sh

![image](https://user-images.githubusercontent.com/9322398/50784727-cc238480-12ae-11e9-90f3-d17ef01c6cae.png)

#### Solución:

Tendréis que indicar manualmente en el `docker-compose.yml` qué versión de imagen tenéis que descargarse para que deje de dar conflicto. Eso se ve fácilmente observando los logs que devuelven los contenedores.

Buscaremos una imágen en **Docker Hub** que solucione esta incidencia. En este caso, se soluciona escribiendo la versión de **[PostgreSQL 11.1-alpine](https://hub.docker.com/_/postgres)** de **[Docker Hub](https://hub.docker.com/)** en el fichero `docker-compose.yml`

![image](https://user-images.githubusercontent.com/9322398/50785278-69cb8380-12b0-11e9-985c-3d429d1a2a9b.png)


