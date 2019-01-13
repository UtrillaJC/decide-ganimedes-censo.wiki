# Gestión de ramas

Las nuevas funcionalidades las trabajará cada miembro en un rama propia, nombrada con su nombre. Una vez se tenga una funcionalidad terminada y revisada se hará merge de la rama master de censo; solucionando los conflictos que pudiera haber; una vez solucionados los conflictos, en local se cambia a la rama master y se hace merge de la rama local que contiene la funcionalidad, una vez eso se hace push al master remoto de censo.

Es decir los cambios hechos en las distintas de ramas de censo así como la rama master de [decide-ganimedes](https://github.com/decide-ganimedes/decide-ganimedes), se combinarán en la rama master de censo. No se podrán combinar los cambios entre otras ramas.

Respecto a la forma de traer los cambio de del proyecto común y subirlos se especifica la sección de [Gestión de los Pull Request](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/wiki/Documento-del-proyecto#gesti%C3%B3n-de-los-pull-request).


![untitled diagram](https://user-images.githubusercontent.com/19238184/51089342-ec01ef00-176b-11e9-8fcc-046a94f2da14.png)

Como se indica en el diagrama, cada rama tiene asociada una rama,el origen de un commit viene marcado por el color, el flujo horizontal marca los merge, el color de las flechas también indica desde donde se están trayendo los cambios.

