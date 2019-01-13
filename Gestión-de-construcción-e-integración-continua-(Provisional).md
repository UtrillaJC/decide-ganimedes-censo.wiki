La **gestión de construcción e integración continua** está parcialmente automatizada con Travis. La configuración final que hemos utilizado construye la aplicación automaticamente cada vez que hacemos un commit a cualquier rama en el repositorio remoto de Github, eso es así para el subsistema [Decide-Ganimedes-Censo](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo) y el repositorio principal [Decide-Ganimedes](https://github.com/decide-ganimedes/decide-ganimedes).

  <p align="center">
  <img src="https://user-images.githubusercontent.com/19238184/51089865-4e5eed80-1774-11e9-9513-9706441ca784.png">
</p>

  <p align="center">
  <b>Imagen XX</b>: Ejemplo de cómo se ejecuta Travis CI en cada rama del repositorio.
</p>


Una vez construido, ejecuta los test para comprobar que la integración de los cambios se ha realizado correctamente por los distintos usuarios, de esta forma conseguimos potenciar **la razón de ser del testing**: **comprobar de forma constante el correcto de funcionamiento de la aplicación cada vez que hay cambios**.

El proceso constaría de de los siguientes pasos simplificados:

- **Paso 1**: Travis se encarga de configurar el sistema operativo y las dependecias del sistema necesarias en su servidor.
- **Paso 2**: Se instalan la dependencias de python indicadas en el fichero [requirements.txt](https://github.com/decide-ganimedes-censo/decide-ganimedes-censo/blob/master/requirements.txt)
- **Paso 3**: Se configura la base de datos.
- **Paso 4**: Se realizan la migraciones de Django.
- **Paso 5**: Se ejecutan los test.

Si todo se ha realizado correctamente, se mostrará en verde, si algo va mal en rojo, a su vez se pueden consultar más detalles en los logs que Travis proporciona, eso se explica mejor en el apartado de gestión de la depuración

![bien](https://user-images.githubusercontent.com/19238184/51089869-63d41780-1774-11e9-9e15-7df12620544d.png)


![errortravis](https://user-images.githubusercontent.com/19238184/51089927-e8269a80-1774-11e9-9e7e-3b8a23b82df2.png)

