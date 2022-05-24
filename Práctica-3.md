![](https://github.com/EstefaniaP/LTAW-Practicas/blob/main/P3/wiki/keyboard-3.jpg?raw=true)

# INDICE

* [Documentación Técnica](#Documentación-Técnica)
  * [Front End](#Front-End)
  * [Back End](#Back-End)
  * [Mejoras](#Mejoras)
* [Manual de Usuario](#Manual-de-Usuario)
* [Enlaces de interés](#Enlaces-de-interés)
* [Autor](#Autor)
* [Licencia](#Licencia)

## Documentación Técnica
En esta práctica se ha realizado un Chat.

### Front End
En diseño de software el front end es la parte del software que interactúa con los usuarios.

Está formado por los archivos chat.html y chat.css, este último define el estilo del archivo html. El archivo html está dividido en:
  * En la cabecera (Head):
    * El formato de texto, en este caso UTF-8.
    * El título de la página.
    * La biblioteca socket.io
    * El fichero javascript del cliente (chat-client.js)
    
  * En el cuerpo (Body):
    * Título del chat.
    * Cuadro de texto para introducir el nombre de usuario.
    * Cuadro de texto donde escribir los mensajes.
    * Display encargado de mostrar los mensajes recibidos.
    * Link con su hoja de estilo CSS.

### Back End

#### Servidor
* Dentro del servidor importamos las siguientes dependencias:
    * http
    * express
    * colors
    * socket.io
* El puerto de escucha del servidor es el puerto 9090.
* Declaración de variables de mensajes de respuesta del servidor y contador de usuarios. 
* Se crea el servidor websockets y se definen los puertos de entrada a la aplicación web.
* Al conectarse un nuevo usuario, el contador aumentará en uno los usuarios.
* Envía un mensaje de bienvenida al usuario que entra en el chat y otro mensaje al resto de usuarios conectados indicando que hay un nuevo usuario en el chat.
* En caso de que el mensaje enviado empieza por "/":
  * No hace replica del mensaje a los demás usuario.
  * El listado de comandos especiales:
    * /help: Mostrará una lista con todos los comandos soportados
    * /list: Devolverá el número de usuarios conectados
    * /hello: El servidor nos devolverá el saludo
    * /date: Nos devolverá la fecha
  * Si no es ninguno de los comando especiales, muestra el mensaje "Comando no válido".

#### Cliente
 * Se obtienen los elementos de la interfaz.
 * Se declara la variable user. Esta es el nombre del usuario que se introduce en el cuadro. Por defecto, si no se introduce ningún nombre  de usuario, el valor será 'Desconocido'.
 * Se crea el websocket, se recibe el mensaje, lo muestra por pantalla y ejecuta el audio introducido a la llegada de mensajes. 
 * Al pulsa intro, se envía mensaje al servidor y el mensaje actual se borra del display para seguir mandando mensajes.

### Mejoras
Las mejoras añadidas a la práctica son:
1. Personalizar el nombre de usuario.
2. Aviso de llegada de mensaje mediante el tono de messenger.


## Manual de Usuario
1. Abrir un terminal e instalar los siguientes paquetes:
    * npm i websocket
    * npm i express
    * npm i socket.io
    * npm i colors

2. Para iniciar el servidor se ejecuta el siguiente comando:
   node chat-server.js 

3. Abrir un navegador (preferiblemente Firefox) e introduce como URL una de las siguientes dos opciones:
    * 127.0.0.1:9090
    * localhost:9090

4. Para acceder al Chat, hacer click en "Unirse al Chat".

5. En caso de querer chatear con un nombre distinto a "Desconocido", introduce el nombre en el cuadro "Introducir nombre de usuario" y presionar "ENTER".

6. Para añadir nuevos usuarios, se debe abrir el navegador de nuevo y se accederá como hasta ahora. 

7. El chat notifica:
    * Nuevas conexiones de usuarios.
    * Cuando un usuario esté escribiendo. 
    * Cuando un usuario abandone el chat

## Enlaces de interés
* [Universidad Rey Juan Carlos](https://www.urjc.es)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones](https://www.urjc.es/etsit)
* Profesor de la asignatura: [Obijuan](https://github.com/Obijuan)
* Equipo: [Apple](https://www.apple.com)

## Autor
* [Estefania Portillo Castro](https://github.com/EstefaniaP)

## Licencia
![](https://github.com/EstefaniaP/LTAW-Practicas/blob/main/P0/attribution-share-alike-creative-commons-license.png?raw=true) 

_Esta licencia te permite descargar todas mis prácticas y compartirlas, siempre que reconozcas mi autoria._