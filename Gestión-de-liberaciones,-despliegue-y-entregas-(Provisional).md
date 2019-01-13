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
Las liberaciones de han gestionado


### Despligue




### Entrega