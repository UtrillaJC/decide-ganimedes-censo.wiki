## Id poniendo las horas por tarea y vuestra estimación de lo que ibais a tardar
```
Usad el formato:

* Tarea #idIssue (si dicha tarea estuviera asociada a una issue), TE: x, TR: y.
  Descripción: (si fuera necesaria, normalmente cuando no pertenece a una issue).

Donde TE es el tiempo estimado, y TR el tiempo que se ha tardado realmente.
```
**Meted las tareas en milestone que corresponda**
 ### M1

Configuración de Django en mi máquina virtual. Tiempo estimado: 30 minutos. Tiempo real: 30 minutos. 

Instalé todos los componentes y ejecuté los comandos indicados en el README del proyecto. Se instaló cada componente satisfactoriamente, aunque mi versión de la máquina virtual no me permitía instalar el mismo IDE que mis compañeros, así que opté por usar el editor de texto SublimeText.

Despliegue del proyecto. Tiempo estimado: 5 mintuos. Tiempo real: 2 horas.

Tuve algunos problemas a la hora de arrancar el servidor, puesto que necesité editar las URLs y algunos archivos. Posteriormente, cuando logré arrancarlo, no podía acceder al panel de administración a pesar de haber creado varios superusuarios. Tras investigar las causas en Internet y probar varias opciones, descubrí que el problema era el método para la construcción del superusuario en sí. Se dan dos opciones para hacerlo, pero el único que me permitió crear un superusuario válido era mediante ./manage.py createsuperuser. Con esto, logré loguearme.

Lectura de tutoriales de Django. Tiempo estimado: 1 hora. Tiempo real: 1 hora.

Leí la documentación oficial de Django para empezar a entrar en contacto con el Framework, aunque me costó entender el funcionamiento del mismo.

Primer contacto con la aplicación. Tiempo estimado: 1 hora. Tiempo real: 2 horas.

Probé a meter una pequeña modificación en la vista para crear un censo, que consistía en mostrar un select desplegable con las IDs de los voting en lugar de un campo de inserción numérico. Mi idea era lograr mostrar el nombre de las votaciones, pero no logré conseguirlo.

Asistencia al M1. Tiempo estimado: 15 minutos. Tiempo real: 15 minutos aproximadamente.

El equipo asistió al M1 y mostró al profesor los avances hechos hasta el momento. Se nos dio feedback, donde se destaca que implementáramos todo lo que pudiéramos para tener el máximo feedback en el siguiente milestone como fuera posible.

Reparto de tareas y creación de primeros issues #1 #2 #3 #4. Tiempo estimado: 10 minutos. Tiempo real: 15 minutos.

Cada miembro escogió una serie de mejoras basadas en la recomendaciones de mejora de Wadobo. Yo me quedé con el frontend de la aplicación.

 ### M2

Toma de decisión del framework a usar para mejorar el aspecto visual de la página. Tiempo estimado: 2 horas. Tiempo real: 3 horas.

Para trabajar todos los módulos con algunos aspectos en común, se tomó a un miembro de cada módulo de Decide-Ganímedes y se debatió qué framework usar, el tipo de fuente y los colores que usaría la página. Se optó por Materializecss, un framework responsive que podía integrarse fácilmente con Django.

Lectura de documentación oficial de Django. Tiempo estimado: 2 horas. Tiempo real: 2 horas.

Leí acerca del funcionamiento de las templates y cómo poder aplicarlas. No obstante, me costaba entenderlo al principio hasta que un compañero de equipo me hizo más claro el funcionamiento del sistema.

Lectura de la documentación de Materialize. Tiempo estimado: 1 hora. Tiempo real: 1 hora y media.

Implementación de una template de prueba. Tiempo estimado: 1 hora. Tiempo real: 6 horas.

Decidí hacer pruebas para familiarizarme con las templates y el framework Django. Tardé mucho en conseguir los resultados que deseaba por comprender del todo cómo funcionaba el framework, pero con el tiempo aprendí a llamar a una template y adaptar Materialize a la plantilla.

Primera versión de la template de listado de censos #4. Tiempo estimado: 1 hora. Tiempo real: 1 hora.

Se preparó un prototipo de la vista de listado de censos para el Milestone 2. Esta mostraba los censos por el ID de la votación, un botón para mostrar sus votantes (representados también por su ID dentro de la base de datos) y unos botones no funcionales para editar y borrar los censos.

Milestone 2. Tiempo estimado: 20 minutos. Tiempo real: 25 minutos.

El equipo recibió feedback acerca de posibles mejoras y cambios que debería hacer sobre el módulo. Se tomó nota de ello y se discutió posteriormente qué se podía y no se podía hacer.

 ### M3

Lectura de documentación de plantillas de Django en la página oficial y buscar información en Internet. Tiempo estimado: 1 hora. Tiempo real: 1 hora y media.

Lectura de la documentación de Materialize. Tiempo estimado: 30 minutos. Tiempo real: 30 minutos.

Releí algunas secciones para revisar la implementación de botones, tablas y otros elementos básicos que usaría posteriormente para las vistas.

Búsqueda de soluciones a problemas que me surgieron durante el desarrollo. Tiempo estimado: 4 horas. Tiempo real: 4 horas.

Tanto si eran problemas con las plantillas como con el código en sí, necesité buscar información acerca de los errores que me surgían, así como de algunos inconvenientes que presenta Materialize. Por ejemplo, busqué información acerca de como editar el formato por defecto que se muestra al usuario al seleccionar un día del mes usando Datepicker, o la distribución de las columnas que componen cada bloque div.

Implementación de la vista de listado de censos definitiva #4. Tiempo estimado: 6 horas. Tiempo real: 8 horas

Durante el desarrollo de la template, se hizo necesario crear pequeños fragmentos de código para darle soporte a la funcionalidad. Cuando terminé la primera versión, se hizo necesario el hacer cambios para hacer más comprensible la interfaz y los datos que se mostraban. Ejemplos de ello fueron: listar los censos por el nombre de su votación, mostrar el email del usuario como enlace a una vista con la lista de todos los censados a una votación, añadir una vista para exportar censos dentro de archivos csv y la funcionalidad necesaria para soportar la edición y borrado de censos. Puesto que hubo varias iteraciones, se tuvo que redistribuir la botonería de la página y editar el código tras esta.

Implementación de vista de edición de censos #4. Tiempo estimado: 3 horas. Tiempo real: 3 horas.

Se necesitó escribir una función en views.py que permitiera editar un censo, pero que en lugar de mostrar los IDs de los votantes y los IDs de las votaciones, se crearan dos desplegables con los nombres de dichos elementos, dando así un identificador mucho más claro para los usuarios.

Implemnetación plantilla de la vista de borrado de censos #4. Tiempo estimado: 3 horas. Tiempo real: 3 horas.

Implementación de plantilla de la vista para importar censos #23. Tiempo estimado: 1 hora. Tiempo real: 1 hora.

Implementación la plantilla de la vista para crear censos con filtros simples #21. Tiempo estimado: 3 horas. Tiempo real: 4 horas.

Creación de la plantilla para la vista de exportar censos #22. Tiempo estimado: 1 hora. Tiempo real: 1 hora.

Al final esta vista se eliminó, pues no se veía la necesidad de usar una vista para un botón cuya única función era dejar descargar un archivo con los censos guardados en la base de datos.

Diseño de plantilla para la vista de creación de censos con filtros personalizados. Tiempo estimado: 3 horas. Tiempo real: 3 horas.

Diseño de plantilla para la vista de visualización de votantes de un censo #18. Tiempo estimado: 3 horas. Tiempo real: 4 horas.

Ajuste de CSS de las distintas vistas #4. Tiempo estimado: 2 horas. Tiempo real: 2 horas y media.

Los elementos de la página usaban el framework Materialize, pero estaban descentrados, o se veían demasiado grandes. Es por ello que necesité reajustar el aspecto visual de la página y recolocar todos los elementos y sus tamaños.

Testing de la aplicación. Tiempo estimado: 1 hora. Tiempo real: 1 hora.

Probé a crear censos mediante filtros, tanto con los simples como con los personalizados; a editarlos y borrarlos, así como a visualizar los votantes de algunos censos que había cambiado; y exportar e importar censos mediante archivos csv.