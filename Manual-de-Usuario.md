# Manual de Usuario

Software Requerido

* JAVA 1.8.0 -Versión IDE de Java
* JDK Java 8 - Version del JDK
* NetBeans 8.2 - Versión del IDE

Como Administrador:

La vista cuenta con dos secciones para ingresar datos y un botón.

1. El nombre de usuario
1. La contraseña

![Imagen donde se registra usuario](https://github.com/EyleenQ/ProyectoRedesEntregable1/blob/master/Registrar%20usuario.PNG)

Una vez ingresado los datos selecciona el botón para registrar al nuevo usuario.

Como Usuario

La vista cuenta con cuatro espacios para ingresar información, un botón para conectar, un sección para ver los archivos locales con un botón para enviar el archivo, una sección para ver los archivos ubicados en el servidor con un botón para obtener uno de esos archivos.

![Interfaz Cliente](https://github.com/EyleenQ/ProyectoRedesEntregable1/blob/master/FTP1.JPG)

1.Inicia sesión

El usuario debe ingresar, su nombre de usuario, contraseña, la dirección del servidor y el puerto(5555).
Luego selecciona el botón de Conectar.
Se le mostrara un resultado con el resultado
De haber algún fallo, se le mostrara que no se pudo iniciar sesión
Si la información es correcta, se le mostrara el éxito del inicio de sesión en la sección de archivos en el servidor, se le mostraran los archivos asociados a el nombre de usuario, ubicados en el servidor.

![Login](https://github.com/EyleenQ/ProyectoRedesEntregable1/blob/master/FTP2.JPG)

2.Ingresa archivos en su carpeta ubicada en el servidor

Para guardar un archivo en la carpeta del servidor asociada al nombre de usuario, deberá iniciar sesión.
Posteriormente buscar en la sección de archivos locales, el archivo que quiere enviar.
Una vez seleccionado selecciona el botón de "Enviar".

![Envio de archivos locales al servidor](https://github.com/EyleenQ/ProyectoRedesEntregable1/blob/master/FTP3.JPG)

3.Recibe archivos ubicados en su carpeta desde el servidor

Cuando se inicio sesión y se muestran los archivos ubicados en el servidor.
Se posiciona sobre el archivo que quiere obtener y le da click.
Luego selecciona el botón de "Descargar", se desplegara las carpetas locales.
Se busca la carpeta donde se quiere guardar el archivo y selecciona el botón de "Save".

Seleccion del archivo a descargar:

![Archivos remotos](https://github.com/EyleenQ/ProyectoRedesEntregable1/blob/master/FTP4.JPG)

Seleccion de carpeta destino para almacenar el archivo descargado:

![Directorio destino](https://github.com/EyleenQ/ProyectoRedesEntregable1/blob/master/FTP5.JPG)


# Manual de usuario técnico

Software Requerido

Para el cliente

* JAVA 1.8.0 -Versión IDE de Java
* JDK Java 8 - Version del JDK
* NetBeans 8.2 - Versión del IDE

Para el server

* JAVA 1.8.0 -Versión IDE de Java
* JDK Java 8 - Version del JDK
* NetBeans 8.2 - Versión del IDE
* MySQL Workbench 8.0 - Versión de la base de datos

Clonar Proyecto

Utilizando la información previa, se instalan las herramientas. Una vez están listas se puede clonar el repositorio.

1. Abrir NetBeans ir a Team->Git->Clone

![Pasos para clonar](https://github.com/EyleenQ/ProyectoRedesEntregable1/blob/master/Clonar.png)

2. En el campo que dice Url del repositorio se ingresa https://github.com/EyleenQ/ProyectoRedesEntregable1.git	

3. En los campo para usuario y clave se ingresar las credenciales correctas.

![Ingreso de credenciales y repositorio](https://github.com/EyleenQ/ProyectoRedesEntregable1/blob/master/clon.PNG)

4. Después dar clic al botón de siguiente y se debe seleccionar la casilla que dice master.

![Selección del master](https://github.com/EyleenQ/ProyectoRedesEntregable1/blob/master/master.PNG)

Instalar Proyecto

* Una vez se tenga el proyecto clonado en NetBeans se debe hacer lo siguiente:
* Abrir el proyecto que desea ejecutar(FTPServer o FTPCliente)
* Buscar la raíz del proyecto y posicionarse sobre esta, específicamente sobre el nombre
* Revisar que tenga los requerimientos asociados mencionados.
* Colocarse en la raíz del proyecto.
* Seleccionar click derecho sobre el proyecto>Build.

![Imagen ejecutar con Build](https://github.com/EyleenQ/ProyectoRedesEntregable1/blob/master/Run.png)


Setup Base de datos

* Abrir MySQL Workbench 8.0
* Selecciona la opción de agregar nueva conexión.
* Ingresar las credenciales que se encuentran guardadas en el proyecto, para obtenerlas:
 	Abrir el proyecto>Source Packages>ConexionBaseDatos>ConexionSQL
* Una vez conectado busca la base de datos nombrada en el proyecto, ubicados en la misma sección mencionada.

Ejecutar Aplicación

Cuando todos los requerimientos estén instalados y listos, se podrá ejecutar la aplicación siguiendo los siguientes pasos: 

1. Abrir NetBeans 8.2

2. Clic derecho sobre el proyecto que fue anteriormente descargado

3. Seleccionar el botón de Run

![Imagen ejecutar con Run](https://github.com/EyleenQ/ProyectoRedesEntregable1/blob/master/Run.png)

Resultados

Cuando el aplicación esta corriendo

El Servidor:

Podremos ingresar los datos de un nuevo usuario y registrarlos en la base de datos y crear su carpeta asociada.
También se podrá permitir la conexión con los clientes, así como enviar y recibir archivos del cliente conectado.

El Cliente:

Tendremos la opción de ingresar los datos para establecer conexión con el servidor.
Una vez establecidas la conexión se tendrá la opción de enviar archivos al servidor para guárdalos en su carpeta asociada.
También se podrá recibir archivos que se encuentren guardados en la carpeta asociada en el servidor.

Clases Utilizadas
-Usuario (String nombreUsuario, String contrasenna)