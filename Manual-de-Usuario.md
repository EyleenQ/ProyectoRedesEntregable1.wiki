Manual de Usuario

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


Punto de vista técnico(como programador ocupo los detalles para modificar)

Lenguaje de programación - JAVA
Servidor de Base de Datos - MySql 

Clases
-Usuario (String nombreUsuario, String contrasenna)