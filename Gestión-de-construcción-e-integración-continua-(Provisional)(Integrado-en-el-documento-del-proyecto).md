La **gestión de construcción e integración continua** está parcialmente automatizada con Travis. La configuración final que hemos utilizado construye la aplicación automaticamente cada vez que hacemos un commit a cualquier rama en el repositorio remoto de Github, eso es así para el subsistema [Decide-Ganimedes-Censo](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo) y el repositorio principal [Decide-Ganimedes](https://github.com/decide-ganimedes/decide-ganimedes).

  <p align="center">
  <img src="https://user-images.githubusercontent.com/19238184/51089865-4e5eed80-1774-11e9-9513-9706441ca784.png">
</p>

  <p align="center">
  <b>Imagen XX</b>: Ejemplo de cómo se ejecuta Travis CI en cada rama del repositorio.
</p>

Una vez construido, ejecuta los test para comprobar que la integración de los cambios se ha realizado correctamente por los distintos usuarios, de esta forma conseguimos potenciar **la razón de ser del testing**: **comprobar de forma constante el correcto de funcionamiento de la aplicación cada vez que hay cambios**.

Travis CI se encarga de forma automática de configurar el sistema operativo y las dependencias del sistema necesarias en su servidor. De forma interna, realiza los siguientes pasos:

- **Paso 1**: se instalan las dependencias de Python indicadas en el fichero [requirements.txt](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/blob/master/requirements.txt)
- **Paso 2**: se configura la base de datos.
- **Paso 3**: se realizan la migraciones de Django.
- **Paso 4**: se ejecutan los test.

Si todo se ha realizado correctamente, se mostrará en verde y si algo sale mal en rojo. A su vez, se pueden consultar más detalles en los logs que Travis proporciona, eso se explica mejor en el apartado de [Gestión de la depuración](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/wiki/Documento-del-proyecto#gesti%C3%B3n-de-depuraci%C3%B3n).

  <p align="center">
  <img src="https://user-images.githubusercontent.com/19238184/51089869-63d41780-1774-11e9-9e15-7df12620544d.png">
</p>

  <p align="center">
  <b>Imagen XX</b>: Caso de éxito en Travis CI para una release.
</p>

  <p align="center">
  <img src="https://user-images.githubusercontent.com/19238184/51089927-e8269a80-1774-11e9-9e7e-3b8a23b82df2.png">
</p>

  <p align="center">
  <b>Imagen XX</b>: Error de Travis CI para una release.
</p>
