# **Milestone 0**

# 2 de octubre de 2018

* El grupo se reunió para tener una primera toma de contacto con el proyecto: se desplegó siguiendo las instrucciones, cosa que se consiguió con éxito.

# 4 de octubre de 2018

* El grupo se reunió de nuevo para poner en marcha la aplicación en Docker, probar a desplegarlo con dicha aplicación y resolver los problemas que surgiesen. Después de dicha reunión, todos fueron capaces de desplegar el proyecto en Docker satisfctoriamente.

# 6 de octubre de 2018

* Los coordinadores de los módulos se reunieron para discutir acerca de varios aspectos del proyecto Decide-Ganímedes.

# 26 de octubre de 2018

* El grupo se inscribió en el portal de opera como Decide-Ganímedes-Censo, con los cuatro integrantes actuales. También se añaden miembros del equipo de Censo al grupo Decide-Ganímedes al grupo de Telegram.

# **Milestone 1**

# 22 de Noviembre de 2018

## Reunión del grupo Decide-Ganimedes

* **Resumen**: hemos debatido sobre la organización que vamos a seguir a lo largo del proyecto entre los distintos grupos.

* **Decisiones escogidas**:
     1. Partiendo del fork realizado al rama principal, cada grupo creará una organización de Github en el que se incluirá a decide-ganimedes y los coordinadores serán responsables de gestionar los Pull Request a la rama. 
     2. Cada equipo subirá las issues que sólo afecten a su módulo en el apartado de issues de su módulo. No obstante, si esta afectara a otros módulos, el issue se creará en la sección de issues del padre.
     3. Se decide que todos los módulos deben trabajar con el mismo framework para maquetar CSS y con un equipo de traducción.
     4. Se discute acerca de la estructura a utilizar de los issues, los pull request y los commits. La decisión final se publicó en la wiki del repositorio padre.

# 24 de Noviembre de 2018

## Reunión de los coordenadores del grupo Decide-Ganimedes

* **Decisiones escogidas**:
     1. Dada a falta de conocimiento de muchos miembros de los módulos de Django, se propuso usar los apuntes de AII como apoyo.
     2. Se habló de mejoras y possibles issues a añadir.
     3. Se habló acerca de la organización de los forks de cada subsistema.
     4. Se aprobó que se abriera la wiki a todos los miembros de decide-ganimedes.

# 26 de noviembre de 2018

* El equipo se reúne para rellenar el formulario del milestone 1 y comprobar que todo está preparado. También aprovecha para empezar a hablar acerca de qué mejoras se van a realizar en el proyecto, y se decide que David y Jesús se van a encargar de los filtros para crear censos, Marta se hará cargo del frontend de la aplicación y Juan Carlos se ocupará de las funciones de importar y exportar censos mediante archivos csv.

# **Milestone 2**

# 27 de Noviembre de 2018

* Se decide crear un grupo de diseño para poner en común el framework de maquetación de CSS y la internacionalización de la aplicación. Cada subgrupo tendrá un integrante en dichos equipos. Jesús se unió al equipo de internacionalización y Marta al de deseño.

# 4 de diciembre de 2018

* En el grupo de Ganímedes-Diseño se decide usar el framework Materialize para maquetar el CSS.

# 6 de diciembre de 2018

* En el grupo de Ganímedes-Diseño se define la fuente, colores, tamaño de fuente y se publica un base.html que se debe incluir en cada vista que se haga.

# 12 de diciembre de 2018

* El equipo se reúne para rellenar el formulario del milestone 2 y comprobar que todo está preparado. Se revisa las preguntas, que los avances hechos funcionen correctamente y se apunta preguntas para hacerle al profesor acerca de los puntos que quedan por hacer, tales como Heroku y feedback acerca de posibles mejoras que añadir al proyecto.

# **Milestone 3**

# 20 de diciembre de 2018

* Un módulo no hizo un pull request de la manera correcta, lo que conllevó el fallo de todos los tests y de la aplicación en general. El proyecto no funciona y la única opción viable es hacer un retroceso en el módulo de autenticación e ir a tutoría a preguntar por posibles soluciones. 

# 22 de diciembre de 2018

* Los coordinadores se reúnen para hablar acerca de las posibles respuestas presentes en los votings. Se decide que las votaciones soporten varias preguntas.

# 24 de diciembre de 2018

* El equipo usa la aplicación Google Hangouts para trabajar en el proyecto, subir commits y resolver conflictos provocados por un error causado por un módulo de Decide-Ganímedes.

# 28 de diciembre de 2018

* Decide-Ganímedes se reúne para dar soluciones al issue #35 que afecta a todos los módulos. Se trabaja con Heroku para sacar una release, se trabaja en tareas de automatización, no se puede crear las etiquetas del proyecto y se convoca otra reunión al día siguiente para seguir trabajando en las releases.

# 29 de diciembre de 2018

* El equipo decide que el formato de las etiquetas sea el siguiente: vM.X.ZZZ-YYYY, donde M es el milestone, X la funcionalidad que añadamos, ZZZ el build_number de Travis e YYYY el año en el que se lance la release. Queda que el módulo Cabina suba sus cambios a Master. 

# 2 de enero de 2018

* En Ganímedes-Diseño se aprueba la idea de colocar un footer en la aplicación.

# 5 de enero de 2018

* El equipo se reúne mediante Google Hangouts para trabajar en el proyecto. En concreto, se reúnen para ayudar a resolver unos problemas con las vistas de listado y creación de censo, pues no se conseguía crear ningún censo usando los filtros. Finalmente, se consiguió solventar el problema.

# 6 de enero de 2018

* En Ganímedes-Diseño se aprueba la edición de la página principal, para mostrar una portada con un par de fotos.

# 7 de enero de 2018

* Se decide que la issue #22 no es necesaria, y por tanto se invalida y cierra dicho issue. 

* Se realiza una reunión mediante Google Hangouts para resolver un problema con la vista de listado de censos; en concreto, para visualizar el nombre de la votación y el email del votante del censo. El problema es resuelto y se suben los cambios al servidor.

# 11 de enero de 2018

**Reunión de Ganímedes**

* Los miembros de Ganímedes se reúnen para hablar acerca de los puntos que hace falta terminar, y de algunos problemas que han surgido. Se necesita arreglar el selector de idioma, el poder votar en el repositorio desplegado de Heroku, quitar el botón de panel de administración del menú principal, poner el footer más pequeño, arreglar el captcha, terminar de maquetar el CSS de los módulos faltantes y activar las librerías de Heroku. Se reparte la tarea y el equipo se pone a trabajar en ello. se decide que el sábado 12 es la fecha límite para subir cambios en los repositorios.

# 13 de enero de 2018

**Reunión de Ganímedes**

* Cierre y entrega del proyecto oficial. Valoración del trabajo y los tiempos imputados en cada tarea. El problema con el repo padre y el pull request ha hecho que nos excedamos en tiempo.