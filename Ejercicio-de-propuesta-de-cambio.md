En este ejercicio describiremos el procedimiento a seguir de un cambio en Decide-Ganimedes-Censo. Para ello, hemos seleccionado el issue **Importación de censo mediante archivos csv** (issue [#1](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/issues/1)). 

Los pasos que hemos seguido para la su implementación son los siguientes:

- **Paso 1**: una vez se haya acordado con los miembros de equipo la implementación del cambio, procedemos a crear un issue, se le asigna la tarea a quién vaya a desarrollarlo, añadimos las etiquetas que correspondan, se añade a un milestone concreto y al tablero Kanban en la columna **Pendientes de hacer**.

- **Paso 2**: cuando se comience a desarrollar el issue por la persona que lo tenga asignado, movemos el issue del tablero Kanban de la columna **Pendientes de hacer** a la columna **En proceso**.

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51090732-d1864080-1780-11e9-9974-77742b735706.png">
</p>

  <p align="center">
  <b>Imagen XX</b>: cambiando el issue a En proceso
</p>

- **Paso 3**: antes de continuar, probamos que los cambios realizados se han implementado correctamente ejecutando la aplicación desde alguno de los IDE explicados en el apartado [Entorno de desarrollo](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/wiki/Documento-del-proyecto#entorno-de-desarrollo).

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51091084-ce418380-1785-11e9-8261-32dd723ef060.png">
</p>

  <p align="center">
  <b>Imagen XX</b>: comprobando que los cambios se han implementado correctamente.
</p>

- **Paso 4**: se creó la template `add_custom_census.html`, añadimos la url correspondiente en `urls.py` y la vista `views.py` para el modulo de census. [Ver commit](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/commit/7872b0fd2337609fff5bc70d209d41f92ece33cf).

  Tal y como tenemos configurado GitHub con Travis CI en Decide-Ganimedes-Censo, los test se ejecutarán al realizar un commit. Si todo ha salido correctamente, podemos continuar. En caso contrario, tendremos que ver que es lo que ha fallado. 
  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51090697-1b225b80-1780-11e9-953b-7443550b9f19.png">
</p>

  <p align="center">
  <b>Imagen XX</b>: Demostración del commit realizado 1
</p>

- **Paso 4**: nuestro coordinador [Jesus Ortíz](https://github.com/Iriabow), aunque podía haber sido otro miembro del equipo aparte del desarrollador, ha comprobado que los cambios realizado son 
correctos y ha movido el issue del tablero Kanban de **En revisión** a la columna **Pendiente de subir a master(censo)**. 

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51090774-9df7e600-1781-11e9-83d8-2a30450255ed.png">
</p>

  <p align="center">
  <b>Imagen XX</b>: cambiando el issue a Pendiente de subir a master(censo)
</p>

- **Paso 5**: una vez que los cambios se hayan volcado en la rama master, movemos el issue del tablero Kanban de **Pendiente de subir a master(censo)** a la columna **Pendiente de Pull Request**. En este momento, nuestro coordinador [Jesus Ortíz](https://github.com/Iriabow) habrá ejecutado el comando git pull con la rama master del fork principal Decide-Ganimedes-Censo para resolver todos los conflictos que puedan subir. Una vez los haya resuelto realizará una petición de Pull Request con el fork principal Decide-Ganimedes-Censo.

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51090898-5a05e080-1783-11e9-8363-81945722f128.png">
</p>

  <p align="center">
  <b>Imagen XX</b>: cambiando el issue a Pendiente de Pull Request
</p>

- **Paso 6**: una vez que el Pull Request haya sido aceptado por algún coordinador del los otros submodulos, movemos la issue de **Pendiente de Pull Request** a **En decide-ganimedes(master)**

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51090842-b4eb0800-1782-11e9-9d75-8ee67c8f62c0.png">
</p>

  <p align="center">
  <b>Imagen XX</b>: cambiando el issue a En decide-ganimedes(master)
</p>

- **Paso 7**: para finalizar, ya podemos cerramos el issue y damos la mejora por implementada.

  <p align="center">
  <img src="https://user-images.githubusercontent.com/9322398/51090983-5a52ab80-1784-11e9-88ac-796bd3afd919.png">
</p>

  <p align="center">
  <b>Imagen XX</b>: cerrando el issue.
</p>



