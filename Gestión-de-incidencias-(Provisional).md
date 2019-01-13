Hemos gestionado las incidencias a través de las issues de Github. Por regla general, cada issue se debe asociar a una tarea concreta (bug, funcionalidad, etc) y se incluye en un tablero Kanban, que controla el estado en el que se encuentra cada una. Cada estado se define una columna del tablero Kanban. 
![issues](https://user-images.githubusercontent.com/19238184/51087848-c8817900-1758-11e9-82ce-82bb26c45b52.png)

A continuación detallamos cada una de ellas:

* Pendientes de hacer: se incluyen aquellas tareas (issues) que todavía no han comenzado.
* En proceso: se incluyen aquellas tareas que están en desarrollo.
* En revisión: se incluyen aquellas tareas en las que su implementación está en proceso de verificación. 
* Pendiente de subir a master (censo): tareas que están pendiente de subir a la rama principal de censo (master).  
* Pendiente Pull-Request: tareas que están preparadas para ser subidas al repositorio principal (decide-ganimedes).
* En decide-ganimedes (master): tareas que están subidas al fork principal (decide-ganimedes).  
![kanban1](https://user-images.githubusercontent.com/19238184/51087858-e058fd00-1758-11e9-942e-8a7412bea6ca.png)

![kanban2](https://user-images.githubusercontent.com/19238184/51087863-e8b13800-1758-11e9-8e8a-6f1913c92884.png)
En cuanto a el título de cada issue, el grupo decide-ganimedes ha establecido que deben ser breve y conciso, teniendo que llevar una descripción que describa el problema con el suficiente detalle como para que alguien ajeno pueda abordarlo.

Las etiquetas utilizadas vienen definidas en [decide-ganimedes](https://github.com/decide-ganimedes/decide-ganimedes/wiki/Documento-del-proyecto#etiquetas-prioridades-y-tipos). 

Si fuera necesario los miebros del equipo comentarán lo que crean necesario en la issue, siendo explicativos y concisos, evitando repeticiones y comentarios irrelevantes.

![comentarios](https://user-images.githubusercontent.com/19238184/51087904-7d1b9a80-1759-11e9-809f-52d3d01e6195.png)

En caso de que una issue sea invalida se etiquetará como invalida, duplicada si estuviera duplicada, se cerrará y se sacará del tablero kanban.

![invalido](https://user-images.githubusercontent.com/19238184/51087918-b6540a80-1759-11e9-98e6-e908ce7c80a5.png)

El issue se cierra cuando una tarea se incluye en la columna "En decide-ganimedes (master)", cerrándose de forma manual.

¿Qué ocurre si surgen algún problema del tipo bug una vez cerrado un issue? Se crea un nuevo issue añadiendole la etiqueta de error correspondiente (bug). Para más información, 
consultar el siguiente enlace:

https://github.com/decide-ganimedes/decide-ganimedes/wiki/Documento-del-proyecto#etiquetas-prioridades-y-tipos	