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

## DEPLOY_TRAVIS ------> 1 para activar releases           #
## USER_TRAVIS --------> usuario de github                 #
 EMAIL_TRAVIS -------> email de github                   #
 MILESTONE_TRAVIS ---> número de milestone               #
 NOMBRE_ZIP ---------> decide                            #
 RAMA_TRAVIS --------> master                            #
 TOKEN_TRAVIS -------> token personal sin encriptar      #




### Liberaciones y licencia
Las liberaciones de han gestionado


### Despligue




### Entrega