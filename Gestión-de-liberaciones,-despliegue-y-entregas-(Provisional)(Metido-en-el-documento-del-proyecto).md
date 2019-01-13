Todo el proceso para realizar las liberaciones (a partir de ahora releases), está automatizado con Travis que genera:

* Las releases.

![travisreleases](https://user-images.githubusercontent.com/19238184/51090490-0395a380-177d-11e9-9db0-34660b41b42f.png)

* El deploy:

![travisdeploy](https://user-images.githubusercontent.com/19238184/51090542-65560d80-177d-11e9-8a64-cc2ab856f663.png)

Y además compruebas previamente que se este en la rama adecuada y el deploy este activado:

![travischeck](https://user-images.githubusercontent.com/19238184/51090550-8159af00-177d-11e9-92b9-b9be711cea1f.png)

Eso se ha conseguido mediante las variables de entorno de Travis.

![settingvariables](https://user-images.githubusercontent.com/19238184/51090565-c8e03b00-177d-11e9-9cd9-cfd8bc0a839f.png)

A continuación de describen dichas variables:

* DEPLOY_TRAVIS → Está variable puede tomar los valores 1 ó 0, 1 si queremos que despliegue en heroku 0 de lo contario.
           
* USER_TRAVIS → Se refiere al usuario de Github de aquel que está configurando la automatización del repositorio.
* EMAIL_TRAVIS → Se refiere al correo de Github de aquel que está configurando la automatización del repositorio.                  
* MILESTONE_TRAVIS → El número del milestone, es la única parte que hay que ir actualizando manualmente conforme se avanza en los milestones             
* NOMBRE_ZIP → Nombre del zip que se generará en la release, en nuestro caso decide-ganimedes-censo.                            
* RAMA_TRAVIS → Rama a la que se hace seguimiento para realizar las releases y el despliegue en heroku cada vez que recibe un commit. 
* TOKEN_TRAVIS → Token personal de Github de aquel que está configurando la automatización del repositorio.

 
### Liberaciones y licencia

Las releases se realizan con la herramienta proporcionada por Github para hacer releases, que a su vez depende de la funcionalidad de git para crear tags, lo tags son un mecanismo que permite versionar los commits poniendoles un nombre.

El formato para las versiones es **M.0.TC-YYYY**, donde M es el número correspondiente el siguiente milestone, TC es el número de veces que se ha ejecutado Travis y YYYY es el año actual.

Cabe destacar que este mecanismo no se ha tenido disponible hasta el milestone 3, por lo que las releases correspondientes al milestone 1 y 2 se han hecho aprovechando la capacida de git de volver atrá en las versiones y comiteandolo poco a poco a la rama [releases](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/tree/releases), mientrás se iba cambiando el número del milestone en la variable MILESTONE_TRAVIS.
Las releases correspondientes al milestone 3 si se han realizado de manera normal.

Esta son nuestras releases: [https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/releases](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/releases)

La [licencia final](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/blob/master/LICENSE) viene dada por la [licencia inicial](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/blob/master/LICENSE) del proyecto, una licencia GNU que obliga a mantener dicha licencia en proyecto derivados, así es también con otras librerías que hemos usado como materialize que tiene licencia MIT, son licencias permisivas y flexibles, por lo que en nuestro proyecto pasan a tener la licencia GNU.

### Despligue

El despliegue se ha realizado usando Heroku, puede verse aquí desplegada la aplicación:

[https://decide-ganimedes-censo.herokuapp.com/](https://decide-ganimedes-censo.herokuapp.com/)

Para ello tras crear el proyecto además de poner el [Procfile](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/blob/master/Procfile) en nuestro directorio raiz del repositorio se debe configurar lo siguiente en heroku:

* Método de despliegue.

![method](https://user-images.githubusercontent.com/19238184/51090933-e2848100-1783-11e9-8cdc-fa6136d29a06.png)

* Buildpacks.

![buildpacks](https://user-images.githubusercontent.com/19238184/51090964-18296a00-1784-11e9-961a-1624d24cfe27.png)

* Variable de Heroku.

![vars](https://user-images.githubusercontent.com/19238184/51090971-2d05fd80-1784-11e9-8a3a-5bc549f55994.png)

### Entrega

La entrega de nuestro proyecto está formada por dos partes por una lado las releases que pone a disposición el código de nuestra aplicación y por otro lado el despliegue de la aplicación en Heroku. Cabe aclarar que las releases permiten diferenciar entre las versiones de desarrollo inestables y las versiones que deben ser estables para poder ser entregadas.