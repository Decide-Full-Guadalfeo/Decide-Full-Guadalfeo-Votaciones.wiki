Configurar y ejecutar el proyecto
---------------------------------
**Para correr el proyecto en local debemos poner en el fichero settings.py el modo debug con: `DEBUG = True`**

Para configurar el proyecto, podremos crearnos un fichero local_settings.py basado en el
local_settings.example.py, donde podremos configurar la ruta de nuestras apps o escoger que módulos
ejecutar.

Una vez hecho esto, será necesario instalar las dependencias del proyecto, las cuales están en el
fichero requirements.txt:

    pip install -r requirements.txt

Tras esto tendremos que crearnos nuestra base de datos con postgres (los nombres que se ponen aquí son de ejemplo, deben usarse los que estén especificados en el fichero local_settings.py):

    sudo su - postgres
    psql -c "create user decide with password 'decide'"
    psql -c "create database decide owner decide"

Entramos en la carpeta del proyecto (cd decide) y realizamos la primera migración para preparar la
base de datos que utilizaremos:

    ./manage.py migrate

Por último, ya podremos ejecutar el módulos o módulos seleccionados en la configuración de la
siguiente manera:

    ./manage.py runserver

Ejecutar con docker
-------------------

Existe una configuración de docker compose que lanza 3 contenedores, uno
para el servidor de base de datos, otro para el django y otro con un
servidor web nginx para servir los ficheros estáticos y hacer de proxy al
servidor django:

 * decide\_db
 * decide\_web
 * decide\_nginx

Además se crean dos volúmenes, uno para los ficheros estáticos y medias del
proyecto y otro para la base de datos postgresql, de esta forma los
contenedores se pueden destruir sin miedo a perder datos:

 * decide\_db
 * decide\_static

Se puede editar el fichero docker-settings.py para modificar el settings
del proyecto django antes de crear las imágenes del contenedor.

Crear imágenes y lanzar contenedores:

    $ cd docker
    $ docker-compose up -d

Parar contenedores:

    $ docker-compose down

Crear un usuario administrador:

    $ docker exec -ti decide_web ./manage.py createsuperuser

Lanzar la consola django:

    $ docker exec -ti decide_web ./manage.py shell

Lanzar tests:

    $ docker exec -ti decide_web ./manage.py test

Lanzar una consola SQL:

    $ docker exec -ti decide_db ash -c "su - postgres -c 'psql postgres'"
Uso del subsistema de votación
-------------------------------------
Una vez tenemos el sistema corriendo, el camino que debemos seguir para usar el subsistema es el siguiente

1. Accedemos al panel de administrador y desde ahí creamos una candidatura sin elegir a los representantes:

![image](https://user-images.githubusercontent.com/56033783/104698764-23685500-5712-11eb-8023-c29941b9760a.png)

A partir de ahora, gracias al equipo de autentificación, los usuarios que se vayan registrando en el sistema se podrán ir uniendo a su convocatoria.

2. Añadimos desde el panel de Auth la entidad que deseamos que certifique las votaciones, en nuestro caso al estar desplegado en local será localhost:

![image](https://user-images.githubusercontent.com/56033783/104698807-2f541700-5712-11eb-9c25-bf2210c4df8a.png)

3. A continuación y una vez que ya se han unido los usuarios deseados a la candidatura (mínimo uno de cada curso, incluido el máster), tenemos que elegir los representantes de la misma y para ello tenemos las votaciones primarias. Para hacerlo, debemos ir al panel de candidaturas, seleccionarla y elegir la acción de realizar votaciones primarias:

![image](https://user-images.githubusercontent.com/56033783/104698862-3e3ac980-5712-11eb-9299-e459d0a8f318.png)

- Y comprobamos que se ha creado la votación:

![image](https://user-images.githubusercontent.com/56033783/104698888-46930480-5712-11eb-9d76-7c4541682147.png)

- Y que están sus preguntas:

![image](https://user-images.githubusercontent.com/56033783/104698914-4f83d600-5712-11eb-9735-e90649cf67e8.png)

- Con sus respectivas opciones:

![image](https://user-images.githubusercontent.com/56033783/104698961-5ca0c500-5712-11eb-9790-dea308ac0a97.png)

3. El siguiente paso es arrancar la votación, para lo que debemos ir al panel de votaciones, seleccionarla y elegir la acción Start:

![image](https://user-images.githubusercontent.com/56033783/104699055-78a46680-5712-11eb-8ac6-7dba74a0f90d.png)

Y añadir a los usuarios que deseemos que voten al censo.

4. Una vez que los usuarios han votados debemos parar la votación desde el panel de votaciones con la acción Stop:

![image](https://user-images.githubusercontent.com/56033783/104699145-9376db00-5712-11eb-959d-e32fd5cfc845.png)

5. Después debemos hacer el conteo, también desde el panel de votaciones con la acción “Tally”:

![image](https://user-images.githubusercontent.com/56033783/104699207-ab4e5f00-5712-11eb-807d-dd8e833ceb0d.png)

- Y podemos comprobar que se han puesto ya los representantes en la candidatura tras contar los votos:

![image](https://user-images.githubusercontent.com/56033783/104699231-b3a69a00-5712-11eb-9c46-4302b97aff5e.png)

6. Ahora ya podemos borrar la votación primaria, para lo que usamos la acción diseñada para ello desde el panel de candidaturas:

![image](https://user-images.githubusercontent.com/56033783/104699252-bf925c00-5712-11eb-9376-819208e2515e.png)

- Y vemos que se ha borrado la votación:

![image](https://user-images.githubusercontent.com/56033783/104699271-c7520080-5712-11eb-9aff-3be6c529bdbd.png)

- Y sus preguntas:

![image](https://user-images.githubusercontent.com/56033783/104699299-cfaa3b80-5712-11eb-86d4-64cc04f31669.png)

7. Ahora que ya tenemos la candidatura con representantes toca celebrar las elecciones generales. Para ello debemos navegar al panel de candidaturas, seleccionar las que queremos que participen (en este ejemplo será solo una) y elegir la acción de crear votación general:

![image](https://user-images.githubusercontent.com/56033783/104699320-d8027680-5712-11eb-8182-391c8977da80.png)

- Y vemos que se crea correctamente:

![image](https://user-images.githubusercontent.com/56033783/104699350-e2247500-5712-11eb-9492-d4562d3ece4d.png)

- Y también sus preguntas:

![image](https://user-images.githubusercontent.com/56033783/104699370-e8b2ec80-5712-11eb-92ce-e88f23d592c0.png)

- Con sus opciones:

![image](https://user-images.githubusercontent.com/56033783/104699395-efd9fa80-5712-11eb-982a-aef1457b7d27.png)

Cabe destacar que para la pregunta de delegación de alumnos, se incluyen como opción todos los alumnos de las candidaturas que no tengan ningún  cargo en la misma.

8. Por último, el proceso para votar en las elecciones generales sería el mismo que hemos explicado para las primarias: start, dejar un tiempo para que voten, stop y tally.

Ejecutar los tests del subsistema
----------------------------

Para poder ejecutar los tests debemos en primer lugar ir al fichero settings.py alojado en decide/decide y comentar las dos últimas líneas:

![image](https://user-images.githubusercontent.com/56033783/104699431-fff1da00-5712-11eb-963c-ae24b0d24ca8.png)

Si no hacemos esto, no sabemos el motivo pero selenium no es capaz de levantar la página para hacer los tests de vista.

Una vez hecho esto, debemos situarnos en la carpeta decide con nuestro venv activado y ejecutar el comando:

    $  ./manage.py test voting -v 2

Y se ejecutarán los tests:

![image](https://user-images.githubusercontent.com/56033783/104699468-10a25000-5713-11eb-96dd-ff5f4d5b7161.png)


Tests de carga del subsistema de votación
------------------------------------
Para los tests de carga debemos tener instalado tanto locust como requests con:

    $  pip install locust

    $  pip install requests

Y tenemos que tener la aplicación corriendo en local un superuser llamado root con contraseña complexpassword.

Una vez instalados, debemos situarnos en la carpeta loadtest y ya podremos ejecutar los tres tests de carga que tenemos:

1. Creación de candidaturas: ejecutable con locust Candidatura que nos crea candidaturas a través de la API de la misma. 

2. Creación de elecciones primarias a través de la API: locust CreatePrimaryVotings

3. Creación de votaciones generales desde la API: locust CreateGeneralVotings. Para que funciones debemos tener una candidatura con id=1 y representantes elegidos.
