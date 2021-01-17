#  **Apartados del documento**
***

## **1.Resumen ejecutivo**
La finalidad de este proyecto es la mejora y/o ampliación funcional del sistema Decide y la integración continua a lo largo de la construccion del proyecto, el cual es un sistema con fines educativos para realización de votaciones online. El proyecto en concreto intenta acercar al alumno la experiencia de cómo será su futuro cercano trabajando con proyectos cuando se encuentren en su puesto de trabajo, además de enseñar a los alumnos cómo realizar una buena gestión de incidencias y de código fuente.

En concreto nosotros hemos desarrollado uno de los subsistemas que forma el sistema Decide, de los cuales se habla más adelante en la sección Descripción del Sistema, en nuestro caso ese subsistema es Votaciones. Los cambios que se han implementados son interpretación nuestra del Pliego de Condiciones, dichos cambios se explican en profundidad en la sección Descripción del sistema al igual que la explicación de los diferentes módulos de Decide. Algunos cambios que se han realizado es la creación de dos tipos de votaciones diferentes, primarias y generales, entre otros, así como la creación de una API para poder crear dichas votaciones. 

Otro punto que destacar son las tecnologías que hemos utilizado para desarrollar el proyecto, de estas se habla mas en profundidad en la sección Entorno de desarrollo, pero se ha utilizado las tecnologías con las que originariamente fue creado Decide. A parte hemos utilizado las herramientas de Travis, Codacy y Heroku. 

### **1.1 Indicadores del proyecto**

| **Miembros del equipo** | **Horas** | **Commits** | **LoC** | **Tests** | **Issues** | **Incremento** |
| --------------------| ----- | ------ | --- | ----- | ------ | ---------- |
| [Carvajal Moreno, Pedro Pablo](https://github.com/pedcarmor)  | 44 | 13 | 823 | 08 | 08 | Creación de la entidad Candidatura |
| [Fernández Fernández, Juan](https://github.com/juaferfer11)  | 62 | 37<sub>1</sub> | 900 | 07 | 15 | Realización del método do_postproc y actualización automática de candidaturas|
| [Ganfornina Triguero, Estefanía](https://github.com/estefaniagan)  | 45 | 15<sub>2</sub> | 981 | 08 | 09 | Realización del método tally y adaptación API votaciones|
| [García Cerrada, Javier](https://github.com/JavierGarCe)  | 58 | 19 | 1036 | 10<sub>3</sub> | 10 | Automatización votación general, actualización clase Voting y creación API votación general|
| [Perejón Barrios, Francisco José](https://github.com/fraperbar)  | 46 | 25<sub>4</sub> | 692 | 07 | 09 | Automación votación primaria y creación de APIs de candidatura y votación primaria|
| [Romero Rioja, Fernando](https://github.com/ferromrio)  | 44 | 15 | 476 | 08 | 09 | Automatización votación general y actualización de la clase Voting|
| **TOTAL**  | 299<sub>6</sub> | 124 | 4908<sub>5</sub> | 48 | 60 | |

**_NOTAS ACLARATORIAS_:**

  * 1: El número de commits es tan elevado debido a lo diversos intentos de despliegue en Heroku. 
  * 2: Se han contabilizado los commits de [Estefaniagantri](https://github.com/Estefaniagantri) al miembro Estefania Ganfornia Triguero ([estefaniagan](https://github.com/estefaniagan)) debido a que realizó esos commits pero con diferente cuenta a la asociada al proyecto.
  * 3: La suma del número de test es 7, pero se le ha añadido los 3 caminos para los test de cargas que ha realizado
  * 4: Al igual que en el caso de la _nota aclaratoria 1_ el número de commits es tan elevado debido a la solución de los errores de las builds en Travis
  * 5: El número de lineas de codigo se ha obtenido de este enlace ([Enlace contributors](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/graphs/contributors)) excepto el compañero Juan Fernández Fernández, que debido a un fallo obtuvo el dato de días anteriores y a eso le añadió a mano el resto de líneas.  
  * 6: Las horas se han obtenido con clockify, se puede ver el informe [aquí](https://uses0-my.sharepoint.com/:b:/g/personal/javgarcer_alum_us_es/EQY6XeGYYXxGkJSsgquFT24BIlH9hTraj8Xy8x6fHMW7Jg?e=56ZPb3).

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

 * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
 * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
 * Test: solo contar los test realizados por el equipo nuevos
 * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
 * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### **1.2 Integración con otros equipos**
Vamos a mencionar a todos los equipos con los cuales hemos realizado la integración y explicar de forma breve en que ha consistido la integración, en el apartado de Descripción del sistema se explica mas en profundidad:
 * [Decide-Full-Guadalfeo-Autentificacion](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Autentificacion): Hemos realizado una petición para que los usuarios puedan seleccionar la candidatura a la que pertenecen.
 * [Decide-Full-Guadalfeo-Cabina](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Cabina): Han tenido tenido que modificar el modelo del voto para poder almacenar la información que las preguntas de las votaciones y se cambió la forma en la que se pasaban los datos encriptados al modificar las votaciones.
 * [Decide-Full-Guadalfeo-Visualizacion](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Visualizacion): Nos pidieron datos nuevos, tuvimos que actualizar el archivo JSON que se pasa al módulo de "Postporc" con los datos solicitados. 

## **2. Descripción del sistema**

Decide es un sistema de votación electrónica cuyo fin es educativo orientado al mundo universitario, su uso está pensado para facilitar las elecciones de delegados de los centros, los delegados de  curso y los candidatos a la delegación de alumnos.  Es un sistema básico de votación cuyo voto es secreto y seguro criptográficamente, además es un sistema modular, es decir, está dividido en subsistemas llamados módulos. Además es de software libre cuyo código base se puede encontrar en el repositorio https://github.com/wadobo/decide, donde se nos ofrece una implementación de referencia 

Este sistema lo componen 8 módulos independientes como se ha mencionado antes, de los cuales ninguno tiene dependencia de lenguaje de programación con los demás, pero están conectados entre sí mediante el uso de APIs. Como consecuencia del uso de APIs permite la distribución de la carga en diferentes máquinas y por ende facilitar la realización de una tarea concreta. 

![Distribución de Decide](https://camo.githubusercontent.com/be57fd0bc7ac24c339a46857620168e278db3b975002022217298c1b7bdc91a6/68747470733a2f2f692e6962622e636f2f6d3633484b58642f436170747572612e706e67)

En la ilustración de arriba podemos observar la distribución de Decide, observamos que se divide en 8 módulos o subsistemas conectados entre sí, como se ha dicho anteriormente en este documento, dicha conexión entre módulos se realiza mediante APIs.
Una vez visto de forma gráfica la distribución de los módulos que componen Decide, vamos a explicar la funcionalidad brevemente de cada uno de estos módulos que hemos visto en la imagen anterior:
* **Authentication (Autentificación)**: Permite la identificación de los usuarios para poder acceder a la votación, y también, si es necesario, el registro de los usuarios.
* **Census (Censo)**: Se encarga de dar acceso, o no, a una votación a los usuarios del sistema.
* **Booth (Cabina de votación)**: La función de este módulo es la de dar una representación visual al proceso de votación.
* **Voting (Votación):** Como hemos visto arriba en el esquema este es el módulo central, ya que todos o casi todos los módulos están relacionados con él, además es el subsistema del que nos ocupamos nosotros. Su funcionalidad principal es la definición de los tipos de votaciones, ya sea generales o primarias, las preguntas que hay en cada una de las votaciones, y la administración de las candidaturas.
* **Mixnet (Recuento):** Este módulo se encarga de la parte criptográfica, es decir su función es la de garantizar la seguridad y el anonimato de los datos cuando se hace el recuento de los votos.
* **Store (Almacenamiento):** La función de este módulo en concreto es la de almacenar los votos cifrados de los votantes para mantener su anonimato.
* **Postproc (Post-procesado)**: Su función es la procesar los datos recibidos del recuento de votos y generar información coherente para el usuario.
* **Visualizer (Visualización):** Este módulo se encarga de mostrar los resultados obtenidos del postprocesado de forma clara y sencilla.

Cabe destacar que toda esta información sobre el sistema Decide ha sido obtenida de la siguiente [wiki](https://github.com/EGCETSII/decide/blob/master/doc/subsistemas.md)

Una vez explicado de forma general cada uno de los diferentes módulos que componen Decide, pasamos a enumerar y explicar los diferentes cambios e incrementos de funcionalidad implementados en “Votación”, como se ha mencionado anteriormente, nuestro módulo:

_Nota: destacar que todos estos cambios que se van a enumerar están sujetos a nuestra interpretación del [Pliego de condiciones](https://1984.lsi.us.es/wiki-egc/index.php/Pliego_de_condiciones_del_proyecto_20-21) por lo cual algunos no son 100% fieles a él._
* **Creación de la entidad Candidatura:** para cumplir con nuestra interpretación del pliego de condiciones hemos creado una nueva entidad, llamada Candidatura. Se han implementado las operaciones de create, update y delete. Estas operaciones se encuentran el panel de administración, en concreto en el apartado de “Voting”. Los usuarios que pertenezca a una candidatura deben incluirse en ella cuando realicen el registro.
Las candidaturas inicialmente se crean vacías por el administrador del sistema, y lo usuarios que se van registrando son los que deben seleccionar en el registro si pertenece a una candidatura y automáticamente se incluye en ella al finalizar el registro.
* **Cambio de la relación de las preguntas con las votaciones:** se ha modificado la relación que había entre las preguntas y las votaciones, en el sistema base solo se permitía un sola pregunta por votación, después de esta modificación permite crear votaciones con todas las preguntas que sean necesarias.
* **Dos tipos de votaciones, votación primaria y general:** se han añadido dos tipos de votaciones disponibles: primarias y generales. En las votaciones primarias solo puede participar una candidatura y solo pueden votar las personas que pertenecen a esa candidatura, estas votaciones se realizan para a elegir a los representantes de dicha candidatura a los diferentes puestos que se someten a votación. 
Sin embargo en las votaciones generales puede votar todo el mundo independientemente si pertenecen o no a una candidatura, en estas votaciones solo pueden participar las candidaturas que hayan realizado anteriormente una votación primaria y en este tipo de votaciones se elige quienes van a ser los delegados de cada curso, los miembros de delegación y para elegir quien va a ser el delegado del centro.
* **Automatización del proceso de creación de votaciones:** una vez creada una candidatura se ha automatizado la creación de votaciones, seleccionando una sola candidatura y eligiendo la opción crear una votación primaria se genera automáticamente una votación de tipo primaria para esa candidatura en concreto, a su vez creando las preguntas necesarias para realizar la votación, una vez terminada la votación automáticamente se actualiza la candidatura con los elegidos para cada puesto. Ocurre lo mismo para la creación de votaciones generales, pero en este caso se debe elegir la opción crear votación general, pueden elegir varias candidaturas, todas ellas deben haber realizado una votación primaria, si no es así aparecerá un mensaje de error en el cual se indicará que la candidatura en cuestión no ha realizado la votación primaria correspondiente. 
* **Creadas nuevas APIs:**  se han creado tres nuevas APIs en concreto, una API para Candidaturas en la cual se incluyen las peticiones de _GET, POST, UPDATE_ y _DELETE_, otra de las API creadas es para las votaciones primarias, que al igual que la API de candidatura, implementa las peticiones de _POST_ y _DELETE_, mientras que la última API está destinada a la creación de votaciones generales, y solo tiene implementado la petición _POST_. 
* **Actualización del recuento y paso de datos al módulo de "Postproc":** se ha actualizado el archivo JSON que se pasaba con los datos de las votaciones que han solicitado los compañeros del módulo de Visualización al módulo de “Postproc”. Alguno de esos datos nuevos que se han incluido en el JSON son: el sexo, la edad, el curso, entre otros.

A continuación, después de explicar todos los cambio e incrementos que hemos realizado, vamos a comentar la relación de nuestro subsistema con el resto de los módulos y las adaptaciones que han sido necesario realizar. Nuestro subsistema se ha integrado con el resto de los subsistemas que forman “Decide-Full-Guadalfeo”, aunque no en la misma medida con todos. Con el módulo que menos integración hemos tenido ha sido con “Decide-Full-Guadalfeo-Autentificacion”, debido a la interpretación del Pliego de condiciones le pedimos que incluyeran una pregunta en el formulario de registro para que los usuarios que pertenecieran a una candidatura pudiesen elegirla y añadirlo automáticamente. 

La integración con el subsistema “Decide-Full-Guadalfeo-Cabina” ha estado influenciada por nuestra interpretación también, han tenido que modificar el modelo del voto para poder almacenar la información de las opciones seleccionadas en las votaciones, además de toda la información que le solicitamos, en un diccionario con los valores encriptados, y por nuestra parte tuvimos que adaptar los métodos: tally y do_postproc.

Y por último nos hemos integrado con “Decide-Full-Guadalfeo-Visualizacion”, como hemos trabajado en el recuento de votos también, nos pidieron modificar en archivo JSON que se pasa con los datos de las votaciones al módulo de “Postproc”, módulo con el cual ellos también han trabajado, añadiendo todos los datos que ellos nos solicitaron.

## **3. Visión global del proceso de desarrollo**

En este apartado daremos una visión global de los distintos procesos que se han seguido durante el desarrollo de todo el proyecto.

Trabajamos a través de la aplicación de Github donde pertenecemos a una organización en la que se encuentran los integrantes de los distintos equipos de nuestro grupo llamado Guadalfeo. Este grupo está organizado de tal forma que se han creado subgrupos en los que cada uno se encarga de implementar los distintos incrementos funcionales para cada submódulo del proyecto Decide.

Cada equipo se encargará de trabajar en los módulos que hayan escogido y deberán poner en común todo el trabajo realizado en los plazos establecidos del proyecto. Para poder realizar dichas tareas necesitaremos crear un repositorio a partir de uno tomado como base, donde se integrarán las distintas funcionalidades que se realizarán durante el proyecto. En nuestro caso, hemos creado un repositorio en el que vamos a trabajar con el submódulo de Voting.

A continuación, vamos a definir las distintas fases y herramientas en las que se compone el desarrollo del proyecto.
* Realización de las reuniones: Se harán principalmente para decidir las tareas que se van a asignar a cada miembro del equipo y para realizar el seguimiento del trabajo realizado. Utilizamos la herramienta Discord para la comunicación entre los integrantes tanto de nuestro equipo como de los demás equipos de los distintos submódulos de decide.

* Creación de Issues: Se crearán las issues en Github correspondientes a los incrementos que le haya sido asignada a los miembros. Las issues se componen de la siguiente información: Nombre (que en caso de ser una incidencia empezará por “Incidencia:” y en otro caso contendrán “TaskXXX:” siendo XXX un identificador), Persona asignada, etiqueta y proyecto.
Las issues pasarán por diferentes estados empezando en “New Issue” a “In progress” cuando se empiece a trabajar en la funcionalidad. Una vez finalizado el trabajo se pasará la issue a “Done” y se revisará y cerrará. En el caso en el que una issue que esté en “Done” contenga algún error que se necesite corregir se podrá volver a su estado de “In progress”, repitiendo el proceso anterior.

* Definición de las ramas: Nos basaremos en GitFlow creando una rama “develop” a partir de la rama “master” donde se integrarán todos los cambios realizados durante el desarrollo del proyecto. En la rama “master” se implementará la versión principal del proyecto, es decir, aquella que se utilizará para los entregables y como versión final. Para trabajar en nuevas funcionalidades se creará una rama “feature” a partir de “develop” y se volverá a incorporar a dicha rama una vez finalizada la función. Estas ramas servirán para implementar nuevas características.
Se creará una rama “fix” para arreglar los posibles bugs que surjan durante el desarrollo del proyecto, creándola a partir de “develop”.

* Definición de las funcionalidades: Para trabajar en las distintas funcionalidades vamos a utilizar la rama que pertenezca a dicha funcionalidad y en la que cada miembro asignado debe empezar con la implementación de lo detallado en la issue. A la hora de subir al repositorio todos los cambios que hayamos realizado, vamos a realizar un commit donde hemos desarrollado una plantilla que hemos definido al comienzo del desarrollo del proyecto y siguiendo el modelo de buenas prácticas de commits.

* Política de Pull-Request: Una vez que cada miembro termine su tarea y realice un cambio en la rama que corresponda y eso suponga un incremento en el proyecto, se hará una pull request con todos aquellos cambios que se consideren oportunos. Se integrarán principalmente a la rama develop desde la rama que se haya trabajado, siguiendo la técnica “peer reviews”, que consiste en que cada desarrollador tendrá asignada una pareja que revisará las pull request y se encargará de aceptar o rechazar los cambios.

* Utilizaremos la herramienta de Travis para que cuando hagamos algún commit a las ramas se ejecuten todas las pruebas disponibles, informándonos de los posibles errores que se produzcan antes de poder mergearlos con las ramas develop y master, ya que no queremos ningún tipo de errores en estas ramas. Debemos tener especial atención en las builds que se realicen en la rama develop, ya que es la rama que se va a mergear directamente con master.

* Codacy: Con esta herramienta conseguiremos realizar un análisis automatizado para nuestro código, donde necesitaremos que solo realice dicho análisis para nuestro repositorio, ya que queremos obtener los resultados para nuestro submódulo y que no interfiera con el de los demás módulos. Desde Codacy seremos capaces de gestionar de una manera mucho más eficiente la calidad de nuestro código así como encontrar posibles fallas de seguridad y los “bad smells” que necesitaremos corregir.

* Heroku: Mediante esta herramienta vamos a ser capaces de desplegar nuestra aplicación de manera remota, ya que al tratarse de un servicio de computación en la nube nos permitirá realizar un alojamiento de la aplicación que estamos desarrollando. Una vez que se haya realizado correctamente el build de Travis en la rama master y sin ningún fallo, se desplegará automáticamente la aplicación en Heroku y estará disponible para todo el mundo, completando así el proceso de desarrollo.

Se pone como ejemplo el siguiente cambio para abordar todo el proceso hasta tenerlo en producción:

Actualizar las pruebas de las votaciones primarias, ya que se ha actualizado el modelo añadiendo nuevos atributos.

Primero crearemos la issue en nuestro repositorio de Github siguiendo las directrices establecidas en el apartado de Gestión de Incidencias. Una vez creada la issue se le asignará a una persona encargada de resolverla y una persona encargada de revisarla. 
A continuación, la issue se pasará a “To Do” cuando se empiece con su realización y se resolverá creando la rama “fix” correspondiente según lo explicado en el apartado de Gestión del código fuente. El desarrollador trabajará en local para que no afecte a nada del proyecto y una vez haya finalizado realizará el commit siguiendo la plantilla establecida en el apartado de Gestión del código fuente y se subirán los cambios a la rama correspondiente, asociando la issue en el mensaje de commit.

Una vez realizado el push al repositorio y observar que están dichos cambios en la rama se deberá realizar una pull request hacia la rama develop, donde se le asignará al compañero que corresponda revisar los cambios que han sido realizados siguiendo lo establecido en el apartado de Gestión del código fuente. Si se dan por buenos los cambios se realizará la pull request y se mergerá la rama a develop. Si, por el contrario, los cambios son rechazados se volverá a trabajar en la misma rama hasta resolver el problema. 

A continuación, el miembro encargado de revisar la issue revisará que esté todo correctamente y seleccionará la incidencia como “Done” y a continuación se procederá con su cierre.

Una vez que se hayan implementado todos los cambios en la rama develop y se compruebe que todo funciona correctamente, se realizará una cobertura en Travis para que corra todos los tests y compruebe que no haya errores antes de integrar los cambios a master. Una vez finalizado el análisis, Travis se pondrá en contacto con la herramienta Codacy para realizar una cobertura del código y comprobar que no haya fallas en el sistema.

Deberemos asociar una release a la rama master para tener el historial de versiones siempre disponible en nuestro módulo.

A continuación, se integrarán los cambios de develop a la rama master donde se volverán a realizar otra vez las coberturas tanto de Travis como de Codacy y se deberá incluir también el despliegue automatizado con Heroku, para que cuando terminen sin ningún fallo se consiga desplegar correctamente.

## **4. Entorno de desarrollo**

En nuestro equipo de desarrollo se han utilizado diversos entornos de desarrollo, los cuales se exponen a continuación:
* 	Por un lado, uno de los miembros del equipo trabaja con WSL (Windows Subsystem for Linux), utilizando una variable virtual que tiene la versión 3.6.9 de Python, utilizando Visual Studio Code para programar.
* 	Después hay otra persona que utiliza una máquina virtual en VirtualBox 6.1 con Ubuntu 20.04, utilizando también Python en su versión 3.8.5 y Visual Studio Code para la programación.
* 	Luego, otra persona usa también VirtualBox 6.1, pero en este caso utiliza una máquina virtual con Ubuntu 20.04 live server, utilizando también Python 3.8.5 y Visual Studio Code para programar.
* 	Por otro lado, hay 2 personas que utilizan Ubuntu 20.04 de forma nativa en sus ordenadores, utilizando ambos la versión 3.8.5 de Python y Visual Studio Code para programar.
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

Para realizar estos pasos, es necesario tener instalado git, postgres, Python 3.6.9 y tener un archivo local_settings.py.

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
* 	Luego, `cd Decide-Full-Guadalfeo-General` y entramos en la carpeta docker con `cd Docker`
* 	Finalmente, dentro de la carpeta hacemos `docker-compose up`




## **5. Gestión de incidencias**
## **5.1 Gestión de incidencias internas**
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

## **5.2 Gestión de incidencias externas**
En el caso de las incidencias externas, se seguirá un procedimiento muy parecido al de las incidencias internas. Distinguiremos 2 tipos de incidencias externas, las que nos hagan **desde otros módulos** o las que nos hagan un **interesado** que no esté directamente implicado en el desarrollo del proyecto, como puede ser nuestro tutor. En el primer caso, nuestro grupo se ha organizado de tal forma que cada subgrupo tiene 2 representantes y es ahí donde se realizan las comunicaciones de un nivel más alto. Entonces, es ahí de donde se sacan los problemas que va teniendo cada grupo y estos son transmitidos por los representantes al equipo encargado de resolverlo. Una vez puestos en conocimiento, se crea la incidencia de la misma forma que hemos visto anteriormente, con la diferencia de que en el título se incluiría una mención al módulo que solicitó la incidencia, por ejemplo “Incidencia-Autenticación: título explicativo” y también se explicaría en la descripción de la incidencia. Un ejemplo de esto sería: https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/issues/55
 
Finalmente tenemos las incidencias externas que nos pongan otros interesados, en este caso el grupo tendría que analizar primero a qué parte del proyecto hace referencia la nueva incidencia y ver quién puede tener más experiencia en esa parte, y a partir de ahí designar a una persona que se encargue de arreglarla y otro la supervise, como se ha hecho hasta ahora, o si es más compleja designar a varias personas que colaboren entre sí y si fuera necesario crear incidencias internas más pequeñas que luego serían resueltas y el resultado del mergeo de estas sería revisado por el grupo en conjunto. El título para estas incidencias sería del estilo "Incidencia-Interesado: título explicativo".


## **6. Gestión del código fuente**

### **6.1 Estructura de la organización**
Para la gestión del código fuente, al estar en un proyecto full, estamos usando una [organización](https://github.com/Decide-Full-Guadalfeo) en GitHub en la que hay un repositorio para cada equipo más un repositorio general.

Cada equipo ha trabajado en su repositorio de forma individual, aunque llevando a cabo las peticiones que se hacían a través de las reuniones generales y por las herramientas de comunicación. En estos repositorios, cada equipo ha definido su modo de trabajo.

Por otro lado, en el repositorio general, se irá subiendo el código de los equipos una vez incrementando en sus propios repositorios. Para ello, hay una rama para equipo. En nuestro caso es la llamada “votacion”. 

Para la entrega del M3 todos los equipos deberán tener en sus respectivas ramas sus incrementos y se hará una reunión grupal para realizar la integración.

### **6.2 Política de ramas**
En nuestro repositorio, estamos usando una política de ramas basada en GitFlow puesto que ya estamos habituados a ellas de asignaturas previas y consideramos que nos facilita la gestión de las ramas y optimiza el flujo de trabajo. 

Por tanto, podemos distinguir dos ramas principales:

- Master: en esta se encontrará la versión en producción y por lo tanto cualquier versión que se suba a ella debe estar ya preparada y comprobada. 

- Develop: en esta rama vamos introduciendo las nuevas funcionalidades y en la que está el código que conformará la siguiente versión planificada del proyecto.

**Cómo desarrollar las ramas de cada feature:**

Para trabajar en las nuevas funcionalidades y en los cambios que deberemos implementar, hemos decidido realizar un enfoque por features.

De esta forma, por cada nueva feature, se creará una rama a partir de la rama develop y que deberán incorporarse siempre a dicha rama develop.

En estas ramas podremos implementar las nuevas características independientemente, y una vez terminadas y probadas, se incorporarán a la rama develop para pasar a las siguientes fases que describimos en los siguientes apartados.

La nomenclatura será feature/taskXXX donde taskXXX es el identificador asociado a la issue en el proyecto de GitHub.

**Preparar los lanzamientos:**

Antes de realizar las entregas del proyecto se deberá producir un lanzamiento, en el cual se encuentren los contenidos de la rama Develop. Estos contenidos estarán compuestos de las diferentes features que serán añadidas a la rama Develop una vez se compruebe que no haya errores.

Los cambios de la rama Release se subirán a Master como a develop (para disponer del código actualizado en esta última rama en caso de que se hagan cambios en la rama de release).

**Cómo abordar los bugs en la fase de implementación:**

Si detectamos algún comportamiento no deseado durante la fase de implementación, deberemos rellenar una incidencia como se indica en la parte pertinente de este documento. Una vez que un miembro del equipo sea asignado a su resolución, deberá crearse una rama de fix desde develop que se llamará fix/nombre donde nombre sea un resumen en dos o tres palabras del fallo que se va solucionar. 

En esta rama deberá implementar los cambios que sean necesarios para la resolución del problema y una vez que esté arreglado esa rama deberá regresar a develop haciendo uso de las pull-requests.

**Cómo abordar los fallos en producción:**

Aunque el código que se suba a master tiene que estar muy bien revisado, sabemos que el software nunca está libre de fallos y, por tanto, cabe la posibilidad de que descubramos bugs en producción.

Cuando esto ocurra, deberemos hacer uso de las ramas de hotfix. Como es lógico, se crearán desde la rama master y su nomenclatura será hotfix/X.Y.X donde X.Y.Z será la versión que se encuentre en ese momento en master.

Una vez que se resuelva el bug, la rama de hotfix deberá devolverse a master, pero también a develop puesto que allí también se encontrará el fallo y no queremos que se reintroduzca en el siguiente lanzamiento. 

### **6.3 Commits**

Cuando debamos realizar una tarea que implique código, deberemos usar los commits para organizar los cambios que se suben. Además, si se siguen un formato concreto como vamos a indicar a continuación, podemos obtener mucha información en GitHub que será de utilidad.

En primer lugar, deberemos realizar commits cuando tengamos algún incremento que queremos que sea recordado y accesible posteriormente, tanto localmente como en remoto cuando hagamos push al repositorio de GitHub.

En cuanto al formato, para los mensajes de commit definiremos una política concreta, de esta forma siempre seguiremos el mismo formato, facilitando el análisis de los commits y además aprovecharemos al máximo las herramientas que ofrecen tanto Git como GitHub.

La política será la siguiente (ténganse en cuenta la línea en blanco):
    
    <type>:<subject>
    
    <body>

Donde:


- Type puede tomar los siguientes valores:
1.  feat: para las features, es decir, añadir nuevas funcionalidades.
2.  fix: para la corrección de código ya implementado,
3.  docs: para la documentación.
4.  refactor: para la refactorización de código existente.
5.  test: para las pruebas.
- Subject será una breve descripción del commit, limitado a 50 caracteres. 
- Body: para explicar qué se ha hecho en el commit, no el cómo, así como la issue asociada al commit.

Un ejemplo de mensaje de commit es el [siguiente](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/commit/5db0673cbdd4ab9bb5cc42979b8817d10762aed6 ):

![imagen](https://user-images.githubusercontent.com/56033783/104607920-9e355f80-5681-11eb-94ab-6d23b3dae629.png)

Y podemos ver que gracias a poner la issue a la que referencia el commit, si entramos en los detalles de dicha [issue](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/issues/69), aparecen los commits:

![imagen](https://user-images.githubusercontent.com/56033783/104608238-f3717100-5681-11eb-83dc-6bbb6895d45d.png)

### **6.4 Pull requests**

Como hemos explicado en la estrategia de ramas, cada miembro del equipo de desarrollo cuando tenga asignada una tarea se creará una rama de feature para realizarla.

 Entonces, una vez que un desarrollador haya terminado su tarea, hará una pull request con lo que haya avanzado. 

Como vamos a seguir la técnica de “peer reviews”, y al tener un número par de miembros, cada desarrollador tendrá una pareja a la que revisará los pull requests que haga y se encargará de hacer el merge una vez compruebe que todo está correcto, y viceversa. En nuestro caso, esas parejas, decididas aleatoriamente, serán:

- Juan Fernández Fernández y Estefanía Ganfornina Triguero.
- Javier García Cerrada y Fernando Romero Rioja.
- Francisco José Perejón Barrios y Pedro Pablo Carvajal Moreno.

Por tanto, al hacer el desarrollador una pull request, deberá poner como revisor a su compañero:

![imagen](https://user-images.githubusercontent.com/56033783/104608366-12700300-5682-11eb-9760-a7fa18d80ca7.png)

El revisor deberá revisar los cambios y darles el visto bueno o denegarlos, en cuyo caso deberá explicar el motivo.

En el siguiente [ejemplo](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/pull/98) vemos un caso en el que ha sido aceptada por un compañero: 

![imagen](https://user-images.githubusercontent.com/56033783/104608429-26b40000-5682-11eb-9c1c-8f2b9dd5d080.png)

En el caso de que el merge no sea trivial y haya que resolver conflictos, será el revisor el encargado de hacerlo.

Por otra parte, para las ramas de fix el enfoque será muy parecido, se pedirá una pull-request de dicha rama a develop pero el revisor en este caso será aquel miembro que redactara la incidencia asociada.


## **7. Gestión de la construcción e integración continua**
Hemos usado la técnica de integración continúa vista en la asignatura y cuya idea la tuvo Martin Fowler. Esta técnica se ha tenido que adaptar a la asignatura debido a ser un proyecto de menor alcance.

El contexto del proyecto es el siguiente: cuatro subequipos con un único repositorio de código general (Decide-Full-Guadalfeo-General) y cada equipo luego con su propio repositorio, Decide-Full-Guadalfeo-Votación en nuestro caso.

Para automatizar los builds se ha usado Travis, la herramienta sugerida en la asignatura [(Aquí nuestro repositorio)](https://travis-ci.org/github/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones). Esto nos ha servido para comprobar que funcionaban los builds y que además el resto de equipos pudieran ver el estado de nuestra rama. Aunque hubo en algún momento tuvimos que trabajar sin integrar la parte de un equipo y por eso empezaron a dar fallos.

En nuestro grupo se lanza Travis con cada rama porque queríamos dar la posibilidad a cada persona que experimentase con travis y que pudiera dejarlo funcionando en su rama, aunque sabemos que no necesariamente debe funcionar en todas, especialmente nos fijaremos en los builds de develop y nos ponemos como obligación que esté correcto antes de fusionarlo con máster.

Los builds también son autotesteables, es decir, travis corre los tests que tenemos preparados por nosotros y nos muestra el resultado, además también hace el coverage por nosotros. Esto es una gran ventaja ya que no necesita consumir recursos de nuestra máquina y podemos centrarnos en otras cosas mientras se terminan de correr los tests y el coverage. Hemos configurado Travis para que solo corra los tests de nuestro módulo, así podemos ver los resultados antes y actuar en consecuencia.

Al tiempo de usar Travis nos pasó como a otros tantos compañeros y es que se nos acabaron los créditos de la prueba gratuita con Travis en travis-ci.com por lo que tuvimos que elegir entre usar travis-ci.org, intentar poner otra cuenta de algún compañero o mover todo el repositorio, primero hemos optado por moverlo todo a travis-ci.org aunque tiene un aviso de que cerrará en varias semanas, si esto ocurriera se trataría la opción de poner la cuenta de algún compañero y ya si no funcionara moveriamos el repositorio con todos los commits e issues a otro repositorio para así resetear el crédito gratuito.
Respecto a la frecuencia de los commits sugerida por esta técnica lo hemos tenido que adaptar dado que era inviable un commit diario debido al alcance del proyecto.

Otra herramienta usada para la integración continua, es Codacy, también sugerida en la asignatura. Herramienta de gran importancia para generar un código de calidad que nos ayude a controlar la deuda técnica y que nos ayude también a hacer nuestro código más entendible para el resto de equipos con los que estamos trabajando, a continuación se puede ver el enlace para nuestro sitio en Codacy. El funcionamiento de esta herramienta es muy similar a otra herramienta como Sonar vista en otras asignaturas.[ Nuestro repositorio en Codacy.](https://app.codacy.com/gh/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/dashboard)

Tanto los badges de Codacy como los de Travis se pueden encontrar en nuestro repositorio de equipo, están puestos en el README para que así sea accesible en la página principal de Github.

En Codacy la rama principal elegida es develop, aunque se pueden ver algunas más. Hemos decido ignorar los módulos de los compañeros (Con "Ignored files" en Codacy" y otros que no estaban cogidos para tener una visión más rápida y fácil del estado de nuestro código.

El primer indicador de la calidad que nos fijamos una vez queremos ver que tantos los builds funcionan como la calidad del código es la esperada es si el build pasa correctamente, esto se puede ver cuando se hace un push en la propia rama con una marca de verificación (✓) verde en caso de haberlo pasado y una equis roja en caso de que falle.

Travis siempre nos ofrece un log, que en el caso de que falle puede estar bien para ver que pruebas han fallado y tratar de arreglarlo, por ejemplo, con el siguiente [log de travis](https://travis-ci.org/github/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/builds/753935361) donde entre otros fallos nos dimos cuenta de que además de que teníamos que arreglar una prueba que ya estaba, una prueba que nos funcionaba en local no funcionaba en Travis y nos ayudó a darnos cuenta de que debíamos meter “selenium” en el archivo “requirements.txt”.

También una vez que Travis estaba arreglado y que todas las pruebas deberían ir correctamente nos dimos cuenta de que había algunas veces que saltaba un error en Travis que se marcaba con una F en lugar de con una E, este error saltaba únicamente en Travis y no en nuestras máquinas y dado que era un error que se arreglaba relanzando el build en aquellas veces que fallaba, pensamos que era un error de la máquina virtual de Travis. 

El resto de indicadores para saber la calidad de los build que se han usado corresponden a Codacy.

El segundo indicador que usamos fue el "coverage", sin embargo, este tenía un número bajo al principio a pesar de que hacíamos pruebas a medida que hacíamos código, aunque los principales métodos y el modelo nuevo (candidatura) fueron probándose a medida que se incrementaba el proyecto, también observamos que si bien el nombre de los métodos aparecía en verde (significa que está cubierto por tests) la función aparecía cubierta de rojo. Por ejemplo el test que prueba crear una primaria desde la API está hecho (test_create_primary_coting_API) pero sin embargo, en Codacy, se puede ver el método en verde pero el resto en rojo. Pensábamos que se podía deber a que Travis no se ejecutaba correctamente al 100% y así fue, ya que una vez arreglado, cuando Travis podía correr las pruebas al completo ya se hacía la cobertura bien marcándonos una alta cobertura y los test marcados correctamente.

Otro indicador que nos llamó la atención fue la complejidad, ya que en nuestro repositorio subió hasta un 7%, quisimos ver las razones de este aumento. Para ello fuimos a “Issues” y en “All patterns” pusimos “mccabee tool” que filtraba por las Issues que tuvieran que ver con la complejidad y vimos que tenía que ver con el tally y con el postproc además de con las APIS. Para los primeros dos métodos pensamos que era mejor no hacer nada ya que eran métodos que requerían esa complejidad. Para las APIS usamos la herramienta [lizard](http://www.lizard.ws/); que sirve para analizar un trozo de código online y vimos como cambiando cada “for in” para borrar los objetos por filtrar los objetos, obtener todos y borrarlos, la complejidad baja de un 20 a un 13.

Un indicador más en que nos hemos fijado es en la calidad del código que nos lo dieron en “C” y no ha bajado en lo que programábamos. Tampoco ha aumentado debido a que las Issues que hemos corregido solo han sido del propio equipo y no externas.

Codacy nos ofrece una gran cantidad de medidores que se pueden ver en el [siguiente enlace.](https://app.codacy.com/gh/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/patterns/list)

También vimos que en cada commit se pueden ver las Issues nuevas que se crean, y las que se solucionan, afortunadamente las creadas no han sido muy grandes. En estos commits también puedes pulsar y nos hemos fijado en que analiza si el commit cumple las convenciones.

Una opción interesante es filtrar por autores, creemos que eso puede dar la oportunidad de identificar errores en personas y que estas personas puedan abandonar una mala práctica que tengan como costumbre.

La Issue más común fue las triples comillas simples y que no terminasen en punto. Seguido de algunos espacios en blanco, estos espacios creemos que alguna vez si sobraban pero otras sin embargo aunque nos lo marque como Issue creemos que ayuda a la legibilidad del código y por ello no se ha corregido.

Antes de juntar nuestro módulo con el de los compañeros se llevaron a cabo dos refactorizaciones con el fin de dejar nuestro código más limpio y entendible para el resto. Para llevar a cabo la primera refactorización se fue filtrando por autores para subsanar los errores pertenecientes a nuestro equipo, con esta primera refactorización se eliminaron 31 Issues, entre ellas la complejidad del método mencionado, pero salieron 19 más esto fue debido a que el eliminar un mal olor hizo que saltara otro (el fallo era cambiar las triples comas simples <‘> por comas dobles <“> y una vez solucionado saltó la Issue de que estos comentarios deben acabar por punto, símbolo de interrogación o de exclamación).

Por lo que se decidió esperar algunos commits que aun quedaban para si en el caso de que se introdujeran nuevas issues arreglarlas juntos a los introducidos con la anterior refactorización. En esta última refactorización se arreglaron 23 Issues y no se introdujo ninguna nueva.

A partir de estas refactorizaciones usamos como indicador también las nuevas issues creadas en cada commit para corregirlas rápidamente.

En los siguientes links se pueden ver las Issues corregidas de la primera refactorización y de la segunda:
* Link del primer commit que corresponde a la [primera refactorización.](https://app.codacy.com/gh/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/commit?bid=21044692&cid=525174947#fixedIssuesView)
 
* Link del segundo commit que corresponde a la [segunda refactorización.](https://app.codacy.com/gh/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/commit?bid=21044692&cid=525238812) 

Por último, viendo que el build se hacía correctamente, que el coverage era lo suficientemente alto (81%), con las issues de codacy mejoradas, se estimó que se estaba en una buena condición para hacer la release y actualizar master. Pese a que Codacy no hiciera el check correcto (debido a que se metieran muchas nuevas issues), sin embargo, mergeamos a máster por considerarlo correcto ya que la refactorización se ha llevado a cabo ya en develop, pensamos que un problema puede ser que al mergear con máster tan tarde el check haya fallado por meter una gran cantidad de issues nuevas de golpe en lugar de poco a poco.


## **8. Gestión de liberaciones, despliegue y entregas**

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

## **9. Ejercicio de propuesta de cambio**
En este apartado se explicará paso por paso el proceso que hay que llevar a cabo para realizar un cambio en el proyecto. Para ello, se analizará una [propuesta real de cambio](https://github.com/Decide-Full-Guadalfeo/Decide-Full-Guadalfeo-Votaciones/issues/53) de nuestro proyecto: Uno de los miembros del equipo ha encontrado un error en las votaciones que deja editarlas aunque ya haya comenzado.

En primer lugar, se crea la incidencia siguiendo la plantilla definida en el apartado de Gestión de incidencias. En este caso se trata de una incidencia de tipo interna y está relacionada con la resolución de un fallo por lo que la incidencia quedaría así:

![image](https://user-images.githubusercontent.com/56033886/104708001-70055d80-571d-11eb-8cac-a30644318f67.png)

Una vez creada la incidencia, esta se encontrará automáticamente en el estado "To do" en el tablero Kanban del proyecto. Cuando la persona asignada comience a trabajar en ella tendrá que moverla a la columna "In progress".

![image](https://user-images.githubusercontent.com/56033886/104708085-88757800-571d-11eb-82c2-be56b55c8bf3.png)

A continuación, la persona asignada creará una rama a partir de la rama "develop" para trabajar nombrándola como se establece en la Gestión del código fuente.

![image](https://user-images.githubusercontent.com/56033886/104708189-a93dcd80-571d-11eb-9b7d-ff91086a3fa7.png)

Una vez creada la rama, se cambia en local a dicha rama para implementar el cambio. Para cambiar de rama se utiliza el siguiente comando:

`git switch fix/editarVotacionesEmpezada`

Antes de implementar el cambio se comprueba el fallo replicando los pasos indicados en la incidencia. Para el despliegue en local se ejecutan los siguientes comandos:

![image](https://user-images.githubusercontent.com/56033886/104708218-b35fcc00-571d-11eb-98b4-9b1541c209ba.png)

Para implementar dicho cambio se utilizará la herramienta Visual Studio Code. En este caso habría que modificar el fichero models.py de Voting.

![image](https://user-images.githubusercontent.com/56033886/104708275-c8d4f600-571d-11eb-8d4e-ac438465ec19.png)

Para comprobar si se ha solucionado el problema, se ejecutarán los mismos pasos indicados en la incidencia y además se creará un test para probar que funciona correctamente.

![image](https://user-images.githubusercontent.com/56033886/104708302-d1c5c780-571d-11eb-91b7-b979df2b509c.png)

Para ejecutar los test, se utilizará el siguiente comando:

`./manage.py test voting --exe`

Una vez probado que funciona correctamente subimos nuestros cambios con los siguientes comandos:

`git add .` 

`git commit -m “fix: Solucionado edición de una votación empezada”`

`git push`

A continuación crea una “pull request” con los cambios que ha realizado y moverá la incidencia de “In progress” a “Done”. Esta pull request deberá ser revisada por la persona indicada en la incidencia. Si todo está correcto, esta persona hace el merge a la rama develop y cerrará la incidencia, en caso contrario deberá mover la incidencia de nuevo a “In progress”. En este caso, todo está correcto por lo que se hace el merge a develop y se cierra la incidencia.

![image](https://user-images.githubusercontent.com/56033886/104708333-dc805c80-571d-11eb-99b5-d97c08389f71.png)

![image](https://user-images.githubusercontent.com/56033886/104708343-df7b4d00-571d-11eb-8734-c090a62c25d7.png)

## **10. Conclusión y trabajo futuro**
Durante este trabajo lo primero a destacar es un uso eficaz de Git. En primer lugar, lo más destacable es lo eficaz del uso de git a través de consola en lugar de estar cambiando entre aplicaciones, por ejemplo, para cambiar de rama, arreglar un commit “--amend", “stagear” archivos, volver al último commit… En general, aunque al principio nos costase un poco más debido a estar acostumbrados a usar otras herramientas como github desktop, creemos que ganamos ágilidad haciendolo desde la consola.

También, aunque al principio nos ralentizaba el escribir una issue siguiendo una convención definida y ha habido algunos fallos, pronto nos acostumbramos y creemos que esto ayuda a tener una mejor trazabilidad y sobre todo al mirar retrospectivamente lo hecho.

Algo que nos ha funcionado bien es el “pair-programming” visto en otras asignaturas que nos ha ayudado a detectarnos errores y a facilitar la colaboración entre compañeros para tareas más complicadas.

Hemos visto en Travis y en Codacy un gran potencial sobre todo en proyectos más grandes, en un par de casos nos ha salvado de mergear ramas que contenian fallos a ramas principales.

En cuanto al trabajo del grupo aislado se ha mantenido una comunicación fluida y en cuanto la programación se ha hecho todo lo que había definido.

En cuanto a la integración con otros equipos se ha mantenido una buena comunicación, lo que ha facilitado la propia integración del código, como cosa a mejorar es que podríamos haber usado más el repositorio general en lugar de vernos el código mutuamente e irlo integrando en nuestro repositorio.
Tampoco se ha hecho un buen uso de Clockify ya que algunos han olvidado apuntar algunos tiempos de trabajo hechos.

En cuanto al trabajo en nuestro equipo ha sido muy fluido, con un reparto equitativo de las tareas y una buena respuesta ante nuevas Issues que iban saliendo.

Como posibles mejoras del programa se incluyen las siguientes:

1.	Una URL más acertadas para las APIS.
2.	Usar un método Delete para las primarias en lugar de pasar una acción por el body en APIS.
3.	Hay funciones que que comparten código en un lugar y otros, se podría crear una función común.
4.	Se podría añadir una función que borren las votaciones generales para dejar el programa limpio una vez celebradas.

