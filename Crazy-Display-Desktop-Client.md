Hola! Bienvenidos a la wiki de la parte del desarrollo de la aplicación para Desktop, esta wiki tratará de explicar el funcionamiento de este software. Desarrollada en el lenguaje de programación Dart, Crazy Display Desktop Client es un programa dirigido a quienes quieren enviar visualizar imágenes y mensajes en una pantalla de forma inalámbrica. para el correcto funcionamiento del programa nos hará falta la ultima versión de flutter para que podamos gozar de sus herramientas.

Nuestra app flutter constará de 1 campo para introducir una IP y un botón habilitados para poder conectarse.

![image](https://github.com/Crazy-Display/DESKTOP/assets/75586073/287a2599-063f-48b8-8fdb-1a20762d8c56)

Una vez nos hayamos conectado seguiremos añadiendo el usuario y la contraseña que nuestro servidor tenga dentro de su base de datos.

![image](https://github.com/Crazy-Display/DESKTOP/assets/75586073/987f973b-0687-4d4b-9ff0-58d41d676f70)

Mensajes que el servidor RPI ha de enviar al DESKTOP para su correcto funcionamiento.

"OK" - Mensaje enviado por el RPI para que la app DESKTOP pueda verificar el usuario<br>
"NOTOK" - Para rechazar el usuario enviado por el usuario cliente.<br>
"Connected" - Mensaje enviado por el servidor para saber si el DESKTOP se ha conectado.<br>