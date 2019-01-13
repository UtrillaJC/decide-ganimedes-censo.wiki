
En los commits, los títulos serán breves y explicativos; deben incluir la referencia a la issue que corresponda y, si necesitamos información, un comentario opcional.

De forma general este proceso se realizará a través de git ejecutando los siguientes comandos para subir los cambios a github:
 
* 1 Comprobar en que rama nos encotramos y cambiar de rama si fuera necesario.
~~~
git branch
git checkout rama
~~~
* 2 Añadir los cambios al stagin area y comitear.
~~~
git add .
git commit -m "Funcionalidad x #nuemroIssue"
~~~
* 3 Y por último se suben los cambios a github.
~~~
git push
~~~

Para bajar los cambios de github a local:
~~~
git pull
~~~

En los pull-request, se seguiran las instrucciones de la wiki principal a través del siguiente enlace:

https://github.com/decide-ganimedes/decide-ganimedes/wiki/Documento-del-proyecto#plantilla-para-la-realizaci%C3%B3n-de-pull-requests--1-2-3

Para facilitar la compresión de cómo se actualiza el código tanto el proyecto principal (decide-ganimedes) como en cada subsistema, facilitamos el siguiente esquema:


![Schema](https://raw.githubusercontent.com/Iriabow/pepe/master/rick.jpg)


No es nada recomendable hacer pull requests desde el proyecto padre a los hijos, pues no tienen sentido a nivel conceptual. La pull request se debe reserva para hacerla desde los hijos al padre y actualizar los forks hijos haciendo uso de git como aparece en el esquema.
