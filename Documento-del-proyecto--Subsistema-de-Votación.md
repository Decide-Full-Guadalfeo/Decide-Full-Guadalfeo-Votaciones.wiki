#  **Apartados del documento**
***

## **Resumen ejecutivo**
***

Rellenar
### **Indicadores del proyecto**

| **Miembros del equipo** | **Horas** | **Commits** | **LoC** | **Tests** | **Issues** | **Incremento** |
| --------------------| ----- | ------ | --- | ----- | ------ | ---------- |
| Apellidos, Nombre  | HH | XX | YY| ZZ | II | Descripción breve|
| Apellidos, Nombre  | HH | XX | YY| ZZ | II | Descripción breve|
| Apellidos, Nombre  | HH | XX | YY| ZZ | II | Descripción breve|
| Apellidos, Nombre  | HH | XX | YY| ZZ | II | Descripción breve|
| Apellidos, Nombre  | HH | XX | YY| ZZ | II | Descripción breve|
| Apellidos, Nombre  | HH | XX | YY| ZZ | II | Descripción breve|

### **Integración con otros equipos**
Rellenar

## **Descripción del sistema**


Rellenar

## **Visión global del proceso de desarrollo**

En este apartado daremos una visión global de los distintos procesos que se han seguido durante el desarrollo de todo el proyecto.

Trabajamos a través de la aplicación de Github donde pertenecemos a una organización en la que se encuentran los integrantes de los distintos equipos de nuestro grupo llamado Guadalfeo. Este grupo está organizado de tal forma que se han creado subgrupos en los que cada uno se encarga de implementar los distintos incrementos funcionales para cada submódulo del proyecto Decide.

Cada equipo se encargará de trabajar en los módulos que hayan escogido y deberán poner en común todo el trabajo realizado en los plazos establecidos del proyecto. Para poder realizar dichas tareas necesitaremos crear un repositorio a partir de uno tomado como base, donde se integrarán las distintas funcionalidades que se realizarán durante el proyecto. En nuestro caso, hemos creado un repositorio en el que vamos a trabajar con el submódulo de Voting.


## **Entorno de desarrollo**

En nuestro equipo de desarrollo se han utilizado diversos entornos de desarrollo, los cuales se exponen a continuación:
* 	Por un lado, uno de los miembros del equipo trabaja con WSL (Windows Subsystem for Linux), utilizando una variable virtual que tiene la versión 3.6.9 de Python, utilizando Visual Studio Code para programar.
* 	Después hay otra persona que utiliza una máquina virtual en VirtualBox 6.1 con Ubuntu 20.04, utilizando también Python en su versión 3.6.9 y Visual Studio Code para la programación.
* 	Luego, otra persona usa también VirtualBox 6.1, pero en este caso utiliza una máquina virtual con Ubuntu 20.04 live server, utilizando también Python 3.6.9 y Visual Studio Code para programar.
* 	Por otro lado, hay 2 personas que utilizan Ubuntu 20.04 de forma nativa en sus ordenadores, utilizando ambos la versión 3.6.9 de Python y Visual Studio Code para programar.
* 	Finalmente, hay otra persona que utiliza Ubuntu 18.04 de forma nativa y que usa también Python en su versión de 3.6.9 y Visual Studio Code para la parte de programación.

Por otro lado, cada miembro del equipo de desarrollo ha utilizado los entornos virtuales de Python para desplegar la aplicación en local y tener todas las dependencias instaladas sin que estas afecten al sistema en el que se vaya a realizar el despliegue. Estas dependencias son: 
* 	Django en su versión 2.0
* 	Pycryptodome en su versión 3.6.6
* 	Django REST Framework en su versión 3.7.7
* 	Django-cors-headers en su versión 2.1.0
* 	Requests en su versión 2.18.4
* 	Django-filter en su versión 1.1.0
* 	Psycopg2-binary en su versión 2.7.4
* 	Django REST Swagger en su versión 2.2.0
* 	Coverage en su versión 4.5.2
* 	Django-nose en su versión 1.4.6
* 	Jsonnet en su versión 0.12.1
* 	Y por último django-heroku y gunicorn.

Estas dependencias, aparte de permitirnos desplegar en local y programar, también nos sirven para el tema de medir la cobertura de las pruebas y para desplegar en Heroku. Además, también se ha necesitado de otras dependencias y herramientas para cosas como las pruebas de carga, las pruebas de interfaz, la gestión de la base de datos, el control de versiones, la grabación de las pruebas de interfaz, el despliegue en contenedores o el despliegue en máquinas virtuales, las cuales son: 
* 	Postgres
* 	Git
* 	Locust
* 	Selenium
* 	El navegador Chromium y su correspondiente chromedriver
* 	La extensión Selenium IDE para Chromium
* 	Docker y todas sus dependencias, así como docker-compose
* 	Podman y todas sus dependencias
* 	VirtualBox, Vagrant y Ansible

A continuación, se exponen los pasos que se deben seguir para la instalación del sistema y desplegarlo en nuestra máquina local:

Para realizar estos pasos, es necesario tener instalado git, postgres, Python 3.6.9.

* 	Primero, para obtener el proyecto en nuestro equipo hacemos ` git clone https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-General.git`
* 	Luego, en la misma carpeta en la que tengamos el repositorio, hacemos ` python3 -m venv nombredelentorno` para crear nuestro entorno virtual.
* 	Después, hacemos `source nombredelentorno/bin/activate/` para abrir el entorno virtual.
* 	Una vez dentro del entorno, hacemos `cd Decide-Full-Guadalfeo-General` y ejecutamos el comando `pip install -r requirements.txt` para tener las dependencias necesarias en nuestro entorno.
* 	Hecho esto, creamos nuestra base de datos en postgres con los siguientes comandos:
1. 	`sudo su – postgres, para abrir postgres`.
1. 	`psql -c "create user decide with password 'complexpassword'"`, para crear nuestro usuario.
1. 	`psql -c "create database decidedb owner decide"`, para crear la base de datos asociada a nuestro usuario.
1. 	`exit`, para salir de postgres.
* 	Ahora, haremos `cd decide` para entrar en la carpeta decide donde se encuentra el archivo manage.py y una vez dentro hacemos:
1. 	`./manage.py migrate`, para realizar las migraciones necesarias a nuestra base de datos.
1. 	`./manage.py createsuperuser`, que iniciará el proceso para crearnos un superusuario en la aplicación y poder acceder a la parte de administración de django. Rellenamos los campos que nos pide. 
1. 	`./manage.py runserver` para lanzar la aplicación, a la cual podremos acceder en http://localhost:8000, y ya tendríamos corriendo decide, solo haría falta ejecutar este comando cada vez que queramos arrancar la aplicación.

Por último, para el que solo quisiera desplegar decide en su máquina y no quiera tocar nada del código, puede optar por usar Docker y seguir los siguientes pasos:

* 	Hacemos ` git clone https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-General.git` para obtener el proyecto.
* 	Luego, `cd Decide-Full-Guadalfeo-General` y entramos en la carpeta docker con “cd Docker`
* 	Finalmente, dentro de la carpeta hacemos `docker-compose up`

También se podría desplegar en una máquina virtual con Vagrant siguiendo los mismos pasos que antes pero entrando en la carpeta vagrant en vez de en docker y haciendo `vagrant up` una vez dentro para lanzar la aplicación.



## **Gestión de incidencias**
Cómo redactar una issue:

Título: Vamos a distinguir tareas en las que se realiza algo para cumplir con los entregables del proyecto, cuyo título sería TaskXXX: explicación breve, e incidencias en las que se arreglen fallos o se configuren aspectos secundarios del proyecto, cuyo título sería Incidencia: explicación breve.

Asignados(roles): Serán 2 miembros del equipo, uno encargado de completarla y otra encargada de revisarla y mergear los cambios si fuera necesario. En las tareas, hemos organizado al equipo en parejas para que uno revise el trabajo del otro, por lo que en la descripción figuraría quién es el encargado de hacerla y quién de revisarla, y en las incidencias la persona que la cree es la responsable de revisar el trabajo de la persona que se la asigne.

Descripción: Explicación detallada de lo que se tiene que hacer y que contenga la información de quién es la persona que tiene que hacerla y quién de revisarla.

Etiquetas(tipo y prioridad): Documentation, Bug, Feature, Configuration, Deployment serán los tipos de incidencias, que vendrán como una etiqueta de la incidencia, y después los tipos de prioridad, que serán Alta,Media y Baja, que también vendrá como una etiqueta.



Cómo se gestiona una incidencia: Cuando se cree una incidencia, esta tiene que ser añadida al proyecto para que esté en el tablero Kanban del mismo. Entonces, una vez creada se pondrá en el estado "To do", luego, la persona encargada de hacerla una vez se ponga con ella la pondrá en estado "In progress", y una vez que termine, la pondrá en "Done" y la persona encargada de revisarla una vez le haya dado el visto bueno la mergeará si es necesario y la cerrará. En el caso de que no le diera el visto bueno, volvería a estar en "In progress" y así sucesivamente.

## **Gestión del código fuente**
Rellenar

## **Gestión de la construcción e integración continua**
**Aún por acabar**
Hemos usado la técnica de integración continúa vista en la asignatura y cuya idea la tuvo Martin Fowler. Esta técnica se ha tenido que adaptar a la asignatura debido a ser un proyecto de menor alcance.

El contexto del proyecto es el siguiente: cuatro subequipos con un único repositorio de código general (Decide-Full-Guadalfeo-General) y cada equipo luego con su propio repositorio, Decide-Full-Guadalfeo-Votación en nuestro caso.

Para automatizar los builds se ha usado Travis, la herramienta sugerida en la asignatura ([Aquí nuestro repositorio](https://travis-ci.com/github/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones)). Esto nos ha servido para comprobar que funcionaban los builds y que además el resto de equipos pudieran ver el estado de nuestra rama. Aunque hubo en algún momento tuvimos que trabajar sin integrar la parte de un equipo y por eso empezaron a dar fallos.

En nuestro grupo se lanza Travis con cada rama porque queríamos dar la posibilidad a cada persona que experimentase con travis y que pudiera dejarlo funcionando en su rama, aunque sabemos que no necesariamente debe funcionar en todas, especialmente nos fijaremos en los builds de develop y nos ponemos como obligación que esté correcto antes de fusionarlo con máster.

Los builds también son autotesteables, es decir, travis corre los tests que tenemos preparados por nosotros y nos muestra el resultado.
Respecto a la frecuencia de los commits sugerida por esta técnica lo hemos tenido que adaptar dado que era inviable un commit diario debido al alcance del proyecto.

Otra herramienta usada para la integración continua, es Codacy, también sugerida en la asignatura. Herramienta de gran importancia para generar un código de calidad que nos ayude a controlar la deuda técnica y que nos ayude también a hacer nuestro código más entendible para el resto de equipos con los que estamos trabajando, a continuación se puede ver el enlace para nuestro sitio en codacy.
([Aquí nuestro repositorio](https://app.codacy.com/gh/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/dashboard?branch=develop))
Tanto los badges de Codacy como los de Travis se pueden encontrar en nuestro repositorio de equipo en github, están puestos en el README para que así sea accesible en la página principal.
 
En Codacy la rama principal elegida es develop, aunque se pueden ver algunas más.

Codacy nos ofrece una gran cantidad de medidores que se pueden ver en [este enlace](https://app.codacy.com/gh/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/patterns/list).


## **Gestión de liberaciones, despliegue y entregas**

Estos procesos se definen con el objetivo de que tengamos una guía concreta que seguir en el momento que nos sea necesario, en la que se contemplan todos los aspectos oportunos y nos permita obtener el mejor rendimiento y la mejor calidad posible.

### Proceso definido para las liberaciones con un apartado explícito de cómo ha elegido la licencia de software para su proyecto

Por un lado, para las liberaciones hemos definido un proceso basado en las experiencias previas que hemos tenido con otras asignaturas y adaptándolas a este proyecto en concreto, de forma que consigamos un proceso útil y sencillo. 

Dicho proceso usa, en primer lugar, las ramas de release de GitFlow. Esto significa, que una vez que se han hecho los incrementos previstos en sus respectivas ramas de feature con sus pruebas asociadas y se traslada a la rama develop usando las pull requests, se crea a partir de esta última rama otra de release. En dicha rama de release (que se nombrará como se indica en el punto 8.4) todos los miembros del equipo se encargarán de hacer comprobaciones al software para asegurar que, tanto los incrementos añadidos como las funcionalidades previas funcionan correctamente y no se introducen fallos a la fase de producción.

Una vez dado el visto bueno por todo los miembros del equipo, se hace una pull request de la rama de release a master, donde se encuentra el código en producción, y se acepta, mergeando la rama de release a master.  Además, se asociará a dicho commit en master una tag de GitHub, cuya nomenclatura se explica en el punto 8.4 con el versionado.

Por otro lado, en cuanto a la licencia del software, nuestro repositorio es un fork del repositorio de la organización de EGCETSII, y dicho repositorio es a su vez es un fork del repositorio de Wadobo. Este último repositorio, el original, incluía el código de Decide con una licencia GNU Affero General Public License 3.0 (AGPL-3.0). Esta licencia es de tipo copyleft y especifica que cualquier continuación del código que esté bajo dicha licencia debe mantenerla. Por tanto, debemos elegir como licencia del software la AGPL-3.0.

### Proceso definido para el despliegue
 
En cuanto al proceso de despliegue, forma parte de nuestra pipeline de integración continua. El código que queremos que se despliegue es el que se encuentra en producción, por tanto, el que está en la rama master. 
De esta forma, cuando se hace un commit a la rama master, se arranca un build en Travis gracias a la configuración especificada en el archivo travis.yml (mirar punto 7) que hará lo siguiente:
* Ejecutar los tests y ver la salida: en el caso de que haya fallos, la build fallará y los integrantes serán comunicados por correo electrónico.
* Llamar a Codacy y comprobar que la cobertura del código.
* Una vez que se han ejecutado los dos pasos anteriores satisfactoriamente, se llama a la herramienta que usamos para el despliegue: Heroku. Para comunicarnos con Heroku sin comprometer nuestra clave de despliegue, la encriptamos usando Travis CLI y un token de nuestro repositorio con scope a repo. Además, se incluye el fichero Procfile, en el que se definen los procesos de release (hace las migraciones, preparando el repositorio para el despliegue) y web (lanza Decide). Además, se modificaron los ficheros requirements.txt y settings.py. Como consecuencia, tenemos que crear un fichero de local_settings para que funcione con travis, y dentro de la fase de script  del travis.yml, copiarlo para que funcione el build.
 
Con todo esto, si el código pasa las comprobaciones pertinentes, al hacer un commit  en master, se desplegará automáticamente dicha versión en nuestro despliegue de Heroku.

### Proceso definido para las entregas

Para realizar una entrega se deberá seguir un proceso específico con el objetivo de asegurar que los entregables son totalmente funcionales, completos y de buena calidad.

En primer lugar, para el código fuente, se deberá hacer una rama de release a partir de develop, como se especifica en el punto 8.1, en la que todos los miembros del equipo deberán hacer una comprobación exhaustiva de que todo funciona correctamente. En el caso de que se encuentren fallos se usarán ramas de fix para darles solución. Una vez que el equipo decida que no hay fallos, se hará una pull request a master y se asociará una tag al commit en el que se realiza la unión de la rama de release a master.

Además, al tratarse nuestro proyecto de la modalidad de integración de 4 o más equipos, debemos integrar nuestro código con el del resto de equipos. Al estar usando una organización con un repositorio para cada equipo y un repositorio general, una vez hecha la liberación en nuestro repositorio, se deberá subir dicha versión al repositorio general. Una vez hecho, habrá que comprobar si la integración funciona correctamente. En caso positivo no habrá que hacer nada más. En caso negativo se comunicará al resto de equipos y se corregirán los fallos que ocurran usando ramas de fix y cooperando con los miembros del equipo con el que falla la integración.

Por otro lado, además del código, los miembros del equipo deberán también repasar la documentación de nuestro subsistema del proyecto, alojada en la wiki de nuestro repositorio. Se realizará una reunión en la que previamente todos los miembros se hayan leído la documentación y hayan anotado los defectos que vean para ponerlos en común y darles solución por consenso.

Una vez comprobado todo lo anterior, los entregables estarán listos para la entrega. Esta se tendrá que realizar de acuerdo al procedimiento que el profesorado nos comunique a través de la wiki de la asignatura.
 
### Política de nombrado e identificación de los entregables

Para la política de nombrado e identificación de los entregables usaremos un versionado semántico, es decir, que el nombre de la versión nos aporta información del nivel de desarrollo del software.

La nomenclatura será X.Y.Z, donde:

* X se denomina “mayor” e indica un gran incremento o mejoras en el software. Además, cuando se incrementa, la Y y la Z se resetean a cero.
* Y es el llamado “menor” y se incrementa cuando se realiza un pequeño cambio en el software, reseteando el valor de Z.
* Z se llama “parche” y se incrementa cuando se corrigen bugs.

Esta política de nombrado se aplicará a las ramas de release que se creen desde develop siguiendo el formato release/X.Y.Z. También se usará cuando dichas ramas se lleven a master, creando una tag en GitHub con el nombre v.X.Y.Z asociada al commit en el que se une la rama release a master.

## **Ejercicios de propuestas de cambio**
Rellenar

## **Conclusión y trabajo futuro**
Rellenar
