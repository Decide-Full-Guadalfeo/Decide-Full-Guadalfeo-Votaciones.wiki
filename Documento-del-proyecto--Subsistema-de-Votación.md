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

Rellenar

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
Rellenar

## **Gestión del código fuente**
Rellenar

## **Gestión de la construcción e integración continua**
Rellenar

## **Gestión de liberaciones, despliegue y entregas**
Rellenar

## **Ejercicios de propuestas de cambio**
Rellenar

## **Conclusión y trabajo futuro**
Rellenar
