Hola! Bienvenidos a la wiki de la parte del desarrollo de la aplicación para Desktop, esta wiki tratará de explicar el funcionamiento de este software. Desarrollada en el lenguaje de programación Dart, Crazy Display Desktop Client es un programa dirigido a quienes quieren enviar visualizar imágenes y mensajes en una pantalla de forma inalámbrica. para el correcto funcionamiento del programa nos hará falta la ultima versión de flutter para que podamos gozar de sus herramientas.

Nuestra app flutter constará de 1 campo para introducir una IP y un botón habilitados para poder conectarse.

![image](https://github.com/Crazy-Display/DESKTOP/assets/75586073/287a2599-063f-48b8-8fdb-1a20762d8c56)

Una vez nos hayamos conectado seguiremos añadiendo el usuario y la contraseña que nuestro servidor tenga dentro de su base de datos.

![image](https://github.com/Crazy-Display/DESKTOP/assets/75586073/d43ee181-9d8f-4100-8791-ea6e3967e6ac)

Una vez hayamos iniciado sesión sucederá el siguiente procedimiento:

Mensajes que el servidor RPI ha de enviar al DESKTOP para su correcto funcionamiento.

"OK" - Mensaje enviado por el RPI para que la app DESKTOP pueda verificar el usuario<br>
"NOTOK" - Para rechazar el usuario enviado por el usuario cliente.<br>
"Connected" - Mensaje enviado por el servidor para saber si el DESKTOP se ha conectado.<br>

Una vez nuestro servidor esté conectado correctamente se nos abrirá las siguientes funcionalidades:

![image](https://github.com/Crazy-Display/DESKTOP/assets/75586073/7c7a1667-faef-4e54-96b5-3cfddc67d139)

1) Drawer que explicaremos más adelante en su apartado, se activa unicamente cuando hayamos contactado con el servidor y tengamos el "OK" del inicio de sesión.
2) El campo de texto se activará para poder enviar mensajes al servidor y los pueda imprimir por pantalla.
3) Botón Desconectar que nos cerrará la conexión con el servidor, y una vez desconectado podremos volver a tener el botón de conectar activo.
4) El botón "Send" será para enviar únicamente el mensaje texto que introduzcamos el el campo de "Message".
5) Cuando hayamos cargado una imagen de "Upload" este botón se habilitará para poder enviar la imagen recién seleccionada.
6) el botón "Upload" nos servirá para poder acceder a los archivos del sistema y seleccionar una imagen PNG o JPG.

## Drawer en flutter

![image](https://github.com/Crazy-Display/DESKTOP/assets/75586073/370de463-1e00-45fe-a3f4-459c46c5777a)

1) Visualizaremos los usuarios conectados dentro del servidor.
2) Visualizaremos la galería de fotos que hayamos seleccionado anteriormente.


## La galería<br>
funciona de manera de que cuando tu subes una imagen, la ruta de la imagen se guarda en un archivo json el cual puedes acceder siempre y cuando exista dentro de tu ordenador, en caso contrario la ruta de la imagen anteriormente existente, será borrada.
![image](https://github.com/Crazy-Display/DESKTOP/assets/75586073/5494f549-a908-477e-9e20-7de32e135089)
![image](https://github.com/Crazy-Display/DESKTOP/assets/75586073/8843fe8d-f4f1-416e-88f9-7bbd70777bad)



