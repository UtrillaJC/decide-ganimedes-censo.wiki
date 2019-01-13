La gestión de construcción e integración continua está parcialmente automatizada con Travis, la configuración final que hemos utilizado construye la aplicación automaticamente cada vez que hacemos un commit a cualquier rama en el repositorio remoto de Github, eso es así para el modulo de censo y el repositorio compartido [decide-ganimedes](https://github.com/decide-ganimedes/decide-ganimedes).


![branch](https://user-images.githubusercontent.com/19238184/51089865-4e5eed80-1774-11e9-9513-9706441ca784.png)
<p align="center>
     **Imagen XX:** dsdasd
</p>

Una vez construido ejecuta los test para comprobar que la integración de los cambios se ha realizado correctamente por los distintos usuarios, de esta forma se potencia la razón de ser de los test que es comprobar de forma constante el correcto de funcionamiento de la aplicación cada vez que hay cambios.

El proceso constaría de de los siguientes pasos simplificados:

* Travis se encarga de configurar el sistema operativo y las dependecias del sistema necesarias en su servidor.
* Se instalan la dependencias de python indicadas en el fichero [requirements.txt](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/blob/master/requirements.txt)
* Se configura la base de datos.
* Se realizan la migraciones de Django.
* Se ejecutan los test.

Si todo va bien se mostrará en verde, si algo va mal en rojo, a su vez se pueden consultar más detalles en los logs que Travis proporciona, eso se explica mejor en el apartado de gestión de la depuración

![bien](https://user-images.githubusercontent.com/19238184/51089869-63d41780-1774-11e9-9e15-7df12620544d.png)


![errortravis](https://user-images.githubusercontent.com/19238184/51089927-e8269a80-1774-11e9-9e7e-3b8a23b82df2.png)

