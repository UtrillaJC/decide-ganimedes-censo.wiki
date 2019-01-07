## Id poniendo todo lo que se os ocurra respecto a la gestión que hemos hecho despues se revisa.

* **Rama de desarrollo en Git**: a la hora de utilizar Git, deberíamos haber creado una rama de desarrollo para fusionar los cambios de las ramas de cada miembro del grupo decide-ganimedes-censo y no combinarlo directamente con master.

* **Configurar correctamente el usuario e email de Git**: a varios de nosotros nos ha ocurrido que por falta de experiencia con la herramienta Git que los commits no aparecían con los autores correctos, provocando que las líneas de código no se contabilizasen de forma adecuada.

![image](https://user-images.githubusercontent.com/9322398/50795887-ff2a4000-12cf-11e9-8ff7-3f2aa59f40d3.png)


* **Formularios y QuerySet**: hay que tener cuidado a la hora de trabajar con los formularios si necesitamos una serie de atributos. De no utilizarse, provocarán errores a la hora de hacer makemigrations y migrate. Para su correcto funcionamiento debemos usar los siguientes campos:

              * ModelChoiceField en lugar de ChoiceField 
              * ModelMutipleChoiceField en lugar de MultipleChoiceField.

![image](https://user-images.githubusercontent.com/9322398/50795464-9c847480-12ce-11e9-94a8-b838efbe7bf2.png)

