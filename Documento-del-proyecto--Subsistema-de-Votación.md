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

A continuación, vamos a definir las distintas fases y herramientas en las que se compone el desarrollo del proyecto.
* Realización de las reuniones: Se harán principalmente para decidir las tareas que se van a asignar a cada miembro del equipo y para realizar el seguimiento del trabajo realizado. Utilizamos la herramienta Discord para la comunicación entre los integrantes tanto de nuestro equipo como de los demás equipos de los distintos submódulos de decide.

* Creación de Issues: Se crearán las issues en Github correspondientes a los incrementos que le haya sido asignada a los miembros. Las issues se componen de la siguiente información: Nombre (que en caso de ser una incidencia empezará por “Incidencia:” y en otro caso contendrán “TaskXXX:” siendo XXX un identificador), Persona asignada, etiqueta y proyecto.
Las issues pasarán por diferentes estados empezando en “New Issue” a “In progress” cuando se empiece a trabajar en la funcionalidad. Una vez finalizado el trabajo se pasará la issue a “Done” y se revisará y cerrará. En el caso en el que una issue que esté en “Done” contenga algún error que se necesite corregir se podrá volver a su estado de “In progress”, repitiendo el proceso anterior.

* Definición de las ramas: Nos basaremos en GitFlow creando una rama “develop” a partir de la rama “master” donde se integrarán todos los cambios realizados durante el desarrollo del proyecto. En la rama “master” se implementará la versión principal del proyecto, es decir, aquella que se utilizará para los entregables y como versión final. Para trabajar en nuevas funcionalidades se creará una rama “feature” a partir de “develop” y se volverá a incorporar a dicha rama una vez finalizada la función. Estas ramas servirán para implementar nuevas características. La nomenclatura que utilizaremos será “feature/TaskXXX” donde “TaskXXX” es el identificador de la issue en Github.
Se creará una rama “fix” para arreglar los posibles bugs que surjan durante el desarrollo del proyecto, creándola a partir de “develop”.

* Definición de las funcionalidades: Para trabajar en las distintas funcionalidades vamos a utilizar la rama que pertenezca a dicha funcionalidad y en la que cada miembro asignado debe empezar con la implementación de lo detallado en la issue. A la hora de subir al repositorio todos los cambios que hayamos realizado, vamos a realizar un commit donde hemos desarrollado una plantilla que hemos definido al comienzo del desarrollo del proyecto y siguiendo el modelo de buenas prácticas de commits, distinguiendo lo siguiente:

        type : subject
	
		body

Donde:
1. Type: Que puede tomar los siguientes valores:
     *  feat: para las features, es decir, añadir nuevas funcionalidades.
     * 	fix: para la corrección de código ya implementado.
     * 	docs: para la creación de toda la documentación.
     * 	refactor: para la refactorización de código existente.
     * 	test: para las pruebas de las funcionalidades implementadas o del funcionamiento de algún proceso en concreto.
2. Subject: Se añadirá una breve descripción del commit realizado, limitado a 50 caracteres. 
3. Body: Donde explicaremos qué se ha hecho en el commit, no el cómo, así como la issue asociada al commit.

* Política de Pull-Request: Una vez que cada miembro termine su tarea y realice un cambio en la rama que corresponda y eso suponga un incremento en el proyecto, se hará una pull request con todos aquellos cambios que se consideren oportunos. Se integrarán principalmente a la rama develop desde la rama que se haya trabajado, siguiendo la técnica “peer reviews”, que consiste en que cada desarrollador tendrá asignada una pareja que revisará las pull request y se encargará de aceptar o rechazar los cambios, realizando el merge en caso de que sean validados. En el caso de que los cambios sean rechazados, se deberá aportar una explicación del porqué y el desarrollador que creó la pull request deberá corregir los errores o cambios que se hayan solicitado y repetir el proceso.
Las parejas que han sido asignadas de manera aleatoria son las siguientes:

     * 	Juan Fernández Fernández y Estefanía Ganfornina Triguero.
     * 	Javier García Cerrada y Fernando Romero Rioja.
     * 	Francisco José Perejón Barrios y Pedro Pablo Carvajal Moreno.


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
## **Gestión de incidencias internas**
El **proceso de gestión de las incidencias internas** es el siguiente:cuando se cree una incidencia, esta deberá ser añadida al proyecto de nuestro repositorio en Github para que esté en el tablero Kanban del mismo, por lo que al crearla automáticamente estará en el estado “To do”. Luego, una vez la persona encargada de resolverla se ponga a ello, moverá la incidencia a la columna “In progress”, que refleja el nuevo estado de la incidencia. Finalmente, en caso de que termine la issue, la persona encargada de resolverla la moverá a la columna “Done”, y luego la persona encargada de revisar su trabajo velará por que la incidencia esté correctamente resuelta. En caso de que lo esté, el revisor o revisora mergeará los nuevos cambios si fuera necesario y cerrará la incidencia. Si no lo estuviera, la volvería a marcar como “In progress” y el encargado de hacerla tendría que repetir el proceso. Lo mismo ocurriría si se hubiese cerrado la incidencia de forma prematura, se reabriría y se volvería a poner en “In progress” y se seguiría el mismo procedimiento de antes.

Para redactar una incidencia, se sigue esta **plantilla** general, que se detallará luego más abajo:

**Título**: Se trata de una explicación breve. El cómo se redacta se explica más abajo.

**Asignados**(roles): Serán 2 miembros del equipo, uno encargado de completarla y otra encargada de revisarla y mergear los cambios si fuera necesario. En las tareas, hemos organizado al equipo en parejas para que uno revise el trabajo del otro, por lo que en la descripción figuraría quién es el encargado de hacerla y quién de revisarla, y en las incidencias la persona que la cree es la responsable de revisar el trabajo de la persona que se la asigne.

**Descripción**: Explicación detallada de lo que se tiene que hacer y que contenga la información de quién es la persona que tiene que hacerla y quién de revisarla.

**Etiquetas**(tipo y prioridad): Documentation, Bug, Feature, Configuration, Deployment serán los tipos de incidencias, que vendrán como una etiqueta de la incidencia, y después los tipos de prioridad, que serán Alta,Media y Baja, que también vendrá como una etiqueta. La prioridad de una incidencia puede variar durante el desarrollo del proyecto.

En lo referente a las incidencias internas de nuestro proyecto, nuestro equipo ha distinguido los siguientes tipos:
* 	Documentation
* 	Bug
* 	Feature
* 	Configuration
* 	Deployment

A continuación, se describirá en qué consiste cada tipo de incidencia y cómo se va gestionando la solución de la misma:

* 	Las incidencias con la etiqueta **Documentation** son aquellas en las que se requiere la redacción de algún tipo de documento que luego debe ser añadido al proyecto. En nuestro caso, las denotamos como tareas que van en el tablero Kanban de nuestro proyecto en GitHub, pero que no requieren la creación de una nueva rama ya que lo que se redacte debe ser incluido en el apartado de la wiki de nuestro repositorio en GitHub que corresponda. Para crear este tipo de incidencia, basta con darle un título descriptivo en el que se indique qué es lo que se debe redactar, de la forma: “Task XXX: título descriptivo” y luego se le añade una breve descripción en la que se explique resumidamente lo que se debe hacer. Este tipo de incidencias las hemos hecho autoasignables ya que el resultado final de la wiki es algo que será revisado en común. Estas incidencias se cerrarán con un comentario indicando el link donde se encuentre el documento redactado(lo más normal es que esté en la wiki). Un ejemplo de esto sería: https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/issues/29 

* 	Las incidencias con la etiqueta **Bug** son aquellas relacionadas con la resolución de algún fallo o comportamiento no deseado de nuestro sistema. En nuestro proyecto, lo que hemos hecho es que si alguien observa un problema, redacte él mismo una incidencia en la que lo explique. Esta incidencia, en caso de tratarse de un fallo, contará de un título descriptivo que indique brevemente dónde está el fallo y luego en la descripción de la misma se explicará más detalladamente cuál es el problema, los pasos que hay que seguir para replicarlo y opcionalmente una imagen que lo muestre y alguna pista para resolverlo. Si se tratara de un comportamiento no deseado, simplemente se indicará qué es lo que está mal y el comportamiento que se desea obtener. En ambos casos, el título sería del estilo “Incidencia: título descriptivo”. Para resolverlas, un ejemplo de esto sería: https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/issues/33 y https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/issues/44 

* 	Las incidencias con la etiqueta **Feature** son aquellas en las que se produce un incremento en la funcionalidad del sistema y se añaden nuevas características. En este caso, el título sería de la forma “Task XXX: título descriptivo”, y la descripción contendría un breve resumen de lo que hay que hacer y los roles asignados, como se explicaba más arriba. Un ejemplo de este tipo de incidencias sería: https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/issues/15 

* 	Las incidencias con la etiqueta **Configuration** son aquellas en las que se configuran y modifican elementos que no suponen un incremento de la funcionalidad como tal, pero que nos permite hacer cosas como desplegar la aplicación en Docker. La creación de este tipo de incidencias sería igual a las de la etiqueta Feature. Un ejemplo de ello sería: https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/issues/5 

* 	Por último, las incidencias con la etiqueta **Deployment**, que son aquellas relacionadas con el despliegue de la página en la web, en nuestro caso en una app de Heroku. La creación de este tipo de incidencias también sigue el mismo procedimiento que las incidencias con la etiqueta “Feature”. Un ejemplo de esto sería: https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/issues/18 

## **Gestión de incidencias externas**
En el caso de las incidencias externas, se seguirá un procedimiento muy parecido al de las incidencias internas. Distinguiremos 2 tipos de incidencias externas, las que nos hagan **desde otros módulos** o las que nos hagan un **interesado** que no esté directamente implicado en el desarrollo del proyecto, como puede ser nuestro tutor. En el primer caso, nuestro grupo se ha organizado de tal forma que cada subgrupo tiene 2 representantes y es ahí donde se realizan las comunicaciones de un nivel más alto. Entonces, es ahí de donde se sacan los problemas que va teniendo cada grupo y estos son transmitidos por los representantes al equipo encargado de resolverlo. Una vez puestos en conocimiento, se crea la incidencia de la misma forma que hemos visto anteriormente, con la diferencia de que en el título se incluiría una mención al módulo que solicitó la incidencia, por ejemplo “Incidencia-Autenticación: título explicativo” y también se explicaría en la descripción de la incidencia. Un ejemplo de esto sería: https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/issues/55
 
Finalmente tenemos las incidencias externas que nos pongan otros interesados, en este caso el grupo tendría que analizar primero a qué parte del proyecto hace referencia la nueva incidencia y ver quién puede tener más experiencia en esa parte, y a partir de ahí designar a una persona que se encargue de arreglarla y otro la supervise, como se ha hecho hasta ahora, o si es más compleja designar a varias personas que colaboren entre sí y si fuera necesario crear incidencias internas más pequeñas que luego serían resueltas y el resultado del mergeo de estas sería revisado por el grupo en conjunto.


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

En primer lugar, para el código fuente, se deberá hacer una rama de release a partir de develop, como se especifica en el punto 8.1, en la que todos los miembros del equipo deberán hacer una comprobación exhaustiva de que todo funciona correctamente. En el caso de que se encuentren fallos se usarán commits de fix para darles solución. Una vez que el equipo decida que no hay fallos, se hará una pull request a master y se asociará una tag al commit en el que se realiza la unión de la rama de release a master.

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
Durante este trabajo lo primero a destacar es un uso eficaz de GitHub. En primer lugar, lo más destacable es lo eficaz del uso de github a través de consola en lugar de estar cambiando entre aplicaciones, por ejemplo, para cambiar de rama, arreglar un commit “--amend", “stagear” archivos, volver al último commit… En general, aunque al principio nos costase un poco más debido a estar acostumbrados a usar otras herramientas como github desktop, creemos que ganamos ágilidad haciendolo desde la consola.

También, aunque al principio nos ralentizaba el escribir una issue siguiendo una convención definida y ha habido algunos fallos, pronto nos acostumbramos y creemos que esto ayuda a tener una mejor trazabilidad y sobre todo al mirar retrospectivamente lo hecho.

Algo que nos ha funcionado bien es el “pair-programming” visto en otras asignaturas que nos ha ayudado a detectarnos errores y a facilitar la colaboración entre compañeros para tareas más complicadas.

Hemos visto en Travis y en Codacy un gran potencial sobre todo en proyectos más grandes, en un par de casos nos ha salvado de mergear ramas que contenian fallos a ramas principales.

En cuanto al trabajo del grupo aislado se ha mantenido una comunicación fluida y en cuanto la programación se ha hecho todo lo que había definido.

En cuanto a la integración con otros equipos se ha mantenido una buena comunicación, lo que ha facilitado la propia integración del código, como cosa a mejorar es que podríamos haber usado más el repositorio general en lugar de vernos el código mutuamente e irlo integrando en nuestro repositorio.
Tampoco se ha hecho un buen uso de Clockify ya que algunos han olvidado apuntar algunos tiempos de trabajo hechos.

En cuanto al trabajo en nuestro equipo ha sido muy fluido, con un reparto equitativo de las tareas y una buena respuesta ante nuevas Issues que iban saliendo.

Como posibles mejoras del programa se incluyen las siguientes:

1.	Una url más acertadas para las APIS.
2.	Usar un método Delete para las primarias en lugar de pasar una acción por el body en APIS.
3.	Hay funciones que que comparten código en un lugar y otros, se podría crear una función común.
4.	Se podría añadir una función que borren las votaciones generales para dejar el programa limpio una vez celebradas.

