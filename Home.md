Welcome to the desafioTecnico wiki!

Despliegue en GCP

Requisitos
* Tener una cuenta en Google Cloud Platform.
* Tener una instancia de App Engine.

Ambiente Google Cloud:
Flexible. Se ejecuta dentro de un contenedor docker, acepta empaquetados JAR.
El costo puede ser elevado, dependiendo del uso.
Capaz de utilizar las características más avanzadas como Java 9

Pasos:
1) Crear la instancia de App Engine
Si es la primera vez, debes crear una instancia de App Engine, para este caso selecciona el lenguaje Java, elige la zona, y espera a que se configure, después verás un tutorial para hacer tu primer despliegue, el cual es opcional.

2) Activar el API de SQL Cloud
En el siguiente enlace https://console.cloud.google.com/apis/library
Buscar exactamente “Cloud SQL Admin API” Nota: antes era llamado “Google Cloud Sql Api”, habilita la API.

3) Con el fin de conectar tu instancia localmente es necesario descargar las claves de cuenta
https://console.cloud.google.com/apis/credentials/serviceaccountkey
* Crear clave de servicio de cuenta.
* Seleccionar App engine default service account
* Seleccionar Json y da clic en crear.

Descargará tus credenciales, deberás copiar el json en el proyecto, busca en el proyecto que descargaste en Github la ruta
src/main/resources/ aquí encontrarás el archivo keys.json sustituye tu json de credenciales aquí.
Ahora tu proyecto está autorizado desde cualquier Ip, por lo que podrás ejecutar en local.

4) Agrega las valores correspondiente a tu proyecto y base de datos puedes buscarlos en el siguiente enlace:
https://console.cloud.google.com/sql/instances
Sustituir en el archivo application.properties.
	spring.cloud.gcp.sql.database-name= YOUR_DATABASE_NAME
	spring.cloud.gcp.sql.instance-connection-name= YOUR:INTANCE:NAME
	spring.datasource.username= YOUR_DATABASE_USER
	spring.datasource.password= YOUR_DATABASE_PASSWORD
	spring.cloud.gcp.project-id= YOUR_PROJECT_ID
	
Ejecutar en Local:
PosiciOnares en la raíz del proyecto y ejecutar:
> mvn install
> mvn clean appengine:run	

Desplegar en Google Cloud
* Configuración Inicial
Debes tener instalado el SDK de google cloud con los componentes de java.
Vamos a iniciar con la configuración
> gcloud init
Se mostrará la siguiente información
Pick configuration to use:
[1] Re-initialize this configuration [default] with new settings
[2] Create a new configuration
Please enter your numeric choice:
Seleccionar 1.

Se mostrarán las cuentas de correo.
Selecciona tu cuenta o agrega una nueva.
Se visualizaran tus proyectos , selecciona tu proyecto correspondiente.
Te pedirá que especifiques una zona, selecciona No para que eliga una recomendada.
Después deberías ver todos tus proyectos, selecciona en el que vas a desplegar, y listo ahora solo tienes que ejecutar el comando de despliegue recuerda que esta se vuelve tu configuración default por lo que si cambias de cuenta o de proyecto deberás volver a hacer este proceso.

Ejecuta el comando (Es importante saltar las pruebas, ya que al comentar las credenciales no tendrá conexión en local y las pruebas fallarán)
mvn appengine:deploy -DskipTests
Notas:
El app.yaml se genera a partir del appengine-web.xml dentro de src/main/webapp/WEBINF por lo que aquí puedes cambiar algunas configuración como el nombre del servicio.