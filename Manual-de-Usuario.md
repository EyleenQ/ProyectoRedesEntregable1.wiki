Manual de Usuario

Software Requerido
Para el cliente
JAVA 1.8.0 -Version IDE de Java
NetBeans 8.2 - Version del IDE

Como Administrador:

La vista cuenta con dos secciones para ingresar datos y un botón.
1.El nombre de usuario
2.La contraseña
Una vez ingresado los datos selecciona el botón para registrar al nuevo usuario.

Como Usuario

La vista cuenta con cuatro espacios para ingresar información, un botón para conectar, un sección para ver los archivos locales con un botón para enviar el archivo, una sección para ver los archivos ubicados en el servidor con un botón para obtener uno de esos archivos.

1.Inicia sesión

El usuario debe ingresar, su nombre de usuario, contraseña, la dirección del servidor y el puerto(5555).
Luego selecciona el botón de Conectar.
Se le mostrara un resultado con el resultado
De haber algún fallo, se le mostrara que no se pudo iniciar sesión
Si la información es correcta, se le mostrara el éxito del inicio de sesión en la sección de archivos en el servidor, se le mostraran los archivos asociados a el nombre de usuario, ubicados en el servidor.

2.Ingresa archivos en su carpeta ubicada en el servidor

Para guardar un archivo en la carpeta del servidor asociada al nombre de usuario, deberá iniciar sesión
Posteriormente buscar en la sección de archivos locales, el archivo que quiere enviar
Una vez seleccionado selecciona el botón de "Enviar"

3.Recibe archivos ubicados en su carpeta desde el servidor

Cuando se inicio sesión y se muestran los archivos ubicados en el servidor
Se posiciona sobre el archivo que quiere obtener y le da clic
Luego selecciona el botón de "Descargar", se desplegara las carpetas locales
Se busca la carpeta donde se quiere guardar el archivo y selecciona el botón de "Save"


Manual de usuario técnico

Software Requerido
Para el cliente
JAVA 1.8.0 -Version IDE de Java
NetBeans 8.2 - Version del IDE

Para el server
JAVA 1.8.0 -Version IDE de Java
NetBeans 8.2 - Version del IDE
MySQL Workbench 8.0 - Version de la base de datos

Clonar Proyecto
Utilizando la informacion previa, se instalan las herramientas. Una vez estan listas se puede clonar el repositorio.

Abrir NetBeans ir a Team->Git->Clone
En el campo que dice url del repositorio se ingresa https://github.com/EyleenQ/ProyectoRedesEntregable1.git	
En los campo para usuario y clave se ingresar las credenciales correctas.
Despues dar clic al boton de siguiente y se debe seleccionar la casilla que dice master.


Instalar Proyecto

Una vez se tenga el proyecto clonado en Netbeans se debe hacer lo siguiente:
Abrir el proyecto que desea ejecutar(FTPServer o FTPCliente)
Buscar la raiz del proyecto y posicionarse sobre esta, especificamente sobre el nombre
Revisar que tenga los requerimientos asociados mecionados
Colocarse en la raiz del proyecto
Seleccionar clic derecho sobre el proyecto>Run


Setup Base de datoss

Abrir MySQL Workbench 8.0
Selecciona la opcion de agregar nueva conexion.
Ingresar las credenciales que s eencuentran guardadas en el proyecto, para obtenerlas:
	Abrir el proyecto>Source Packages>ConexionBaseDatos>ConexionSQL
Una vez conectado busca la base de datos nombrada en el proyecto, ubicados en la misma seccion mencionada.


Ejecutar Aplicacion

Cuando todos los requerimeintos esten instalados y listos, se podra ejecutar la aplicacion siguiendo los siguentes pasos: 
1. Abrir NetBeans 8.2
2.Clic derecho sobre el proyecto que fue anteriormente descargardo
3. Selecionar el boton de Run

Resultados

Cuando el aplicacion esta corriendo

El Servidor:

Podremos ingresar los datos de un nuevo usuario y registrarlos en la base de datos y crear su carpeta asociada.
Tambien se podra permitir la conexion con los clientes, asi como enviar y resibir archivos del cliente conectado.

El Cliente:

Tendremos la opcion de ingresar los datos para establecer conexion con el servidor.
Una vez establecidad la conexion se tendra la opcion de enviar archivos al servidor para guardalos en su carpeta asociada.
Tambien se podra recibir archivos que se encuentren guardados en la carpeta asociada en el servidor.

Clases Utilizadas
-Usuario (String nombreUsuario, String contrasenna)