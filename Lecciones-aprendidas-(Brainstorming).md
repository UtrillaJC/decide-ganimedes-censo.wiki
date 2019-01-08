# Id poniendo todo lo que se os ocurra respecto a la gestión que hemos hecho despues se revisa.

## Rama de desarrollo en Git
A la hora de utilizar Git, deberíamos haber creado una rama de desarrollo para fusionar los cambios de las ramas de cada miembro del grupo decide-ganimedes-censo y no combinarlo directamente con master. De esa forma, master estará siempre estable y en la rama de trabajo podremos combinar los cambios de funcionalidades parcialmente implementadas.

***

## No añadir identificadores de los issues en los mensajes de los commits

Al principio se decidió que para mejorar la gestión de los issues en Docker, se añadiría una referencia de dicho issue en el mensaje de cada commit. Si es para un proyecto que no tiene ningún fork  puede ser una buena solución. El problema viene cuando dichos commits se suben al fork principal, ya que dichos issues hacen referencia al commit hijo y no al commit padre, por lo que al comprobar con qué issue corresponde, solo buscará issues en el fork en el que se encuentre, es decir, si estamos en un fork padre y miramos el issue en el commit, este hará una mala referencia pensando que es un issue del padre y no del hijo.


***


## Comprendiendo el significado de Pull Request

Cuando hacemos un fork, estamos haciendo una copia de ese repositorio del que sí somos propietarios. Al ser propietarios, podemos realizar cambios y subirlos.

La manera de sugerir al propietario del repositorio que queremos colaborar, es hacer un Pull Request. 

Un Pull Repuest no es más que una solicitud para que el propietario se baje tus cambios (mediante una referencia, generalmente en una rama), y si le cuadran los cambios realizados en el repositorio, el propietario fusiona e incorpora tus cambios en el repositorio principal.

**Aunque no fue nuestro caso, el problema que tuvieron algunos subgrupos de decide-ganimedes fue que al final del 2º Milestone hacían Pull-Request para descargar los datos y commits directamente sobre el fork principal, provocando múltiples errores.**

![Schema](https://raw.githubusercontent.com/Iriabow/pepe/master/rick.jpg)


***

## Configurar correctamente el usuario e email de Git
A varios de nosotros nos ha ocurrido que por falta de experiencia con la herramienta Git que los commits no aparecían con los autores correctos, provocando que las líneas de código no se contabilizasen de forma adecuada.

![image](https://user-images.githubusercontent.com/9322398/50795887-ff2a4000-12cf-11e9-8ff7-3f2aa59f40d3.png)

### **Configuración en un sistema Linux (probado en [Ubuntu 18.04 Bionic Beaver [x64]](http://releases.ubuntu.com/18.04/ubuntu-18.04.1-desktop-amd64.iso))**:

Para poder utilizar Git necesitamos especificar el nombre y el correo del autor que ha realizado un cambio. Para ello podemos configurarlos de dos formas distintas:

**Configuración local:** cada repositorio tiene su propia configuración. Para ello utilizaremos los siguientes comandos:

    git config user.name <tuNombre>
    git config user.email <tuEmail@email.com>

Esto genera un fichero en `.../directorioDelProyecto/.git/` de nombre `config` con las preferencias de usuario.

Si queremos borrar cualquiera de los datos añadidos ejecutamos los siguientes comandos sobre el directorio del proyecto:

    git config --unset user.name
    git config --unset user.email

**Configuración global**: la misma configuración para todos los repositorios del sistema. Para ello utilizaremos los siguientes comandos:

    git config --global user.name <tuNombre>
    git config --global user.email <tuEmail@email.com>


Esto genera un fichero en `/home/[usuario]/` de nombre `.gitconfig` con tus preferencias de usuario.


Si queremos borrar cualquiera de los datos añadidos ejecutamos los siguientes comandos:

    git config --global --unset user.name
    git config --global --unset user.email


***


## Formularios y QuerySet
Hay que tener cuidado a la hora de trabajar con los formularios si necesitamos una serie de atributos. De no utilizarse, provocarán errores a la hora de hacer makemigrations y migrate. Para su correcto funcionamiento debemos usar los siguientes campos:

    ModelChoiceField en lugar de ChoiceField 
    ModelMutipleChoiceField en lugar de MultipleChoiceField.

![image](https://user-images.githubusercontent.com/9322398/50795464-9c847480-12ce-11e9-94a8-b838efbe7bf2.png)


***

## Versiones de las imágenes utilizadas en docker-compose.yml

Al hacer uso del script generado para realizar el despliegue de docker, se produce un error, el cual nos informa que la base de datos postgreSQL no tiene una versión válida. Pero estos errores no han sido por el script.

![image](https://user-images.githubusercontent.com/9322398/50798518-f12ced00-12d8-11e9-940d-117d023c824e.png)


En determinadas máquinas Linux (no en todas) aparecen errores en el despliegue debido a que el fichero `docker-compose.yml` se descarga determinadas versiones que causan conflictos con el resto de contenedores.

**Sistema operativo de pruebas**: [Ubuntu Bionic Reaver 18.04 [x64]](http://releases.ubuntu.com/18.04/ubuntu-18.04.1-desktop-amd64.iso) 

Desconozco porque ocurre, ya que a mi me pasó y lo solucioné editando el `docker-compose.yml` para que descargase una versión concreta y se solucionó, pero por diversos motivos, tuve que formatear mi equipo y al desplegarlo con la configuración del `docker-compose.yml` por defecto volvió a funcionar. No se si estará relacionado con las dependencias del sistema operativo local. 

### Visualización de errores de los contenedores:

 * **Opción 1**: mediante el comando sudo docker-compose logs
 * **Opción 2**: opción 7 con el demonio de Docker ACTIVO en el script dockerManager.sh

![image](https://user-images.githubusercontent.com/9322398/50784727-cc238480-12ae-11e9-90f3-d17ef01c6cae.png)

### Solución:

Tendréis que indicar manualmente en el `docker-compose.yml` qué versión de imagen tenéis que descargarse para que deje de dar conflicto. Eso se ve fácilmente observando los logs que devuelven los contenedores.

Buscaremos una imágen en **Docker Hub** que solucione esta incidencia. En este caso, se soluciona escribiendo la versión de **[PostgreSQL 11.1-alpine](https://hub.docker.com/_/postgres)** de **[Docker Hub](https://hub.docker.com/)** en el fichero `docker-compose.yml`

![image](https://user-images.githubusercontent.com/9322398/50785278-69cb8380-12b0-11e9-985c-3d429d1a2a9b.png)

