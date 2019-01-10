# Gestión del censo en Decide-Ganímedes

## Grupo 1

## ID de opera: [129](http://opera.eii.us.es/egc/public/trabajo/ver/id/129)

## Miembros del grupo

* [Ortiz Calleja, Jesús](https://github.com/Iriabow): 5
* [Ramírez González, Marta](https://github.com/chainwarden16): 5
* [Romero Esparraga, David](https://github.com/davidromesp): 5
* [Utrilla Martín, Juan Carlos](https://github.com/UtrillaJC): 5

## Resumen

## Introducción del contexto

## Descripción del sistema

## Planificación del proyecto

## Entorno de desarrollo

En Decide-Ganimedes-Censo hemos elegido dos entornos de desarrollo (IDE) dependiendo de la experiencia de cada miembro: 
 - [PyCharm Professional  2018.3](https://www.jetbrains.com/pycharm/download/download-thanks.html) (con licencia de la Universidad de Sevilla).
 - [Sublime Text 3.1.1](https://www.sublimetext.com/3) (Unregistered version)

La configuración de cada entorno de desarrollo depende del sistema operativo que se haya utilizado. La lista de sistemas operativos utilizados junto al entorno de desarrollo utilizado se detallan a continuación:

   | Miembro | Sistema operativo utilizado | Entorno de desarrollo |
   | --- | --- | --- | 
   | [Ortiz Calleja, Jesús](https://github.com/Iriabow) | Manjaro 18.0.2 (enlace de descarga no disponible) | [PyCharm Professional  2018.3](https://www.jetbrains.com/pycharm/download/download-thanks.html) |
   | [Ramírez González, Marta](https://github.com/chainwarden16) | [Máquina virtual Lubuntu 18.04 Bionic Beaver [x64] de OSBoxes](https://sourceforge.net/projects/osboxes/files/v/vb/33-Lb--t/18.10/L181064.7z/download) | [Sublime Text 3.1.1](https://www.sublimetext.com/3) |
   | [Romero Esparraga, David](https://github.com/davidromesp) | [Windows 10](https://software-download.microsoft.com/pr/Win10_1809Oct_Spanish_x64.iso?t=584f85d8-5dd8-46ff-9ce0-55ecdfcf1554&e=1547206623&h=8f861b3773ee936dde8e5605c01c51c1) | [PyCharm Professional  2018.3](https://www.jetbrains.com/pycharm/download/download-thanks.html) |
   | [Utrilla Martín, Juan Carlos](https://github.com/UtrillaJC) | [Ubuntu 18.04 Bionic Beaver [x64]](http://releases.ubuntu.com/18.04/ubuntu-18.04.1-desktop-amd64.iso) | [PyCharm Professional  2018.3](https://www.jetbrains.com/pycharm/download/download-thanks.html) |


***

### Instalación de PyCharm Professional 2018.3

#### Descarga de licencia de la Universidad de Sevilla

- **Paso 1**: rellenamos los datos de [este formulario](https://www.jetbrains.com/shop/eform/students) utilizando el correo de la Universidad de Sevilla para obtener nuestra licencia. 

   ![image](https://user-images.githubusercontent.com/9322398/50969949-438c2a80-14e0-11e9-9840-f33c7560cd12.png)

- **Paso 2**: confirmamos la petición envíada por JetBrains redirigiendo a un documento de subscripción.

   ![image](https://user-images.githubusercontent.com/9322398/50970113-cc0acb00-14e0-11e9-8ebb-33940192c16d.png)

- **Paso 3**: aceptamos el documento de subscripción

   ![image](https://user-images.githubusercontent.com/9322398/50970322-63701e00-14e1-11e9-930e-e908a0e37e54.png)

- **Paso 4**: si todo ha salido bien, nos aparecerá un mensaje de aprobación de la solicitud. Acto seguido nos logueamos en la cuenta de JetBrains.

   ![image](https://user-images.githubusercontent.com/9322398/50970482-c661b500-14e1-11e9-856d-74101dea470c.png)

- **Paso 5**: nos aparecerá la licencia disponible y lista para descargar haciendo clic en **Download activation code**.

![image](https://user-images.githubusercontent.com/9322398/50970745-8fd86a00-14e2-11e9-96c6-bc1e099125a1.png)

#### Añadiendo la licencia de a Pycharm Professional

- **Paso 1**: copiamos el contenido de la licencia de PyCharm.

    ![image](https://user-images.githubusercontent.com/9322398/50971248-d5e1fd80-14e3-11e9-800d-12b4d3d7dd31.png)

- **Paso 2**: pegaremos la licencia abriendo el entorno de desarrollo en Help > Register > Activation code

    ![image](https://user-images.githubusercontent.com/9322398/50971577-9c5dc200-14e4-11e9-9bb4-abff98f6ab56.png)



#### Instalación de PyCharm Professional 18.04 sobre Ubuntu 18.04 Bionic Beaver [x64]: 

- **Paso 1**: Para evitar problemas con las dependencias del sistema operativo se ha optado por instalar como paquete snap. Podemos hacer de [dos formas](https://snapcraft.io/pycharm-professional):

  * Usando la tienda de Software de Ubuntu:

    ![image](https://user-images.githubusercontent.com/9322398/50967594-d32ddb00-14d8-11e9-833a-2b9fa96fa2e0.png)

   * Mediante interfaz de comandos: 

         sudo snap install pycharm-professional --classic
 
#### Instalación de PyCharm Professional sobre Manjaro 18.0.2 [x64]:


#### Instalación de PyCharm Professional sobre Máquina virtual Lubuntu 18.04 Bionic Beaver [x64] de OSBoxes:


#### Instalación de Pycharm Professional sobre Windows 10:


***


### Configuración de las dependencias


**Virtualenv** es una herramienta para usar entornos virtuales. Con ellos podemos mantener los paquetes de nuestros proyectos agrupados y separados de los paquetes de otros proyectos.

Para la instalación de virtualenv utilizamos el gestor de paquetes pip que suele venir incluido con la instalación de Python. 

**Nota**: el repositorio principal que usa pip para encontrar paquetes de código abierto es Python Package Index (PyPI). 

- **Paso 1**: instalamos virtualenv mediante el gestor de paquetes pip utilizando el comando: 

         pip install virtualenv
 
  **Importante**: no importa que la versión de python que utilicemos en pip en Ubuntu sea 2.7, ya que, cuando creemos un nuevo entorno virtual, podremos instalar la versión de Python que necesitemos. 

- **Paso 2**: creamos el entorno virtual con un nombre determinado y la versión de Python que necesitemos. 

        virtualenv nombreEntorno --python=python3.6
        source ./bin/activate: inicia el entorno virtual de trabajo
        deactivate: para el entorno virtual de trabajo
 
