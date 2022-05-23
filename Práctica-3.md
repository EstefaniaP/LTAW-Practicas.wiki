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

Este proyecto, esta compuesto por un único archivo de JavaScript llamado tienda.js , que lo ejecutaremos con node.js.

En este archivo nos encontraremos lo siguiente:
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
* En caso de que el mensaje enviado empieza por "\":
  * No hace replica del mensaje a los demás usuario.
  * Muestra el listado de comandos especiales:
    * /help: Mostrará una lista con todos los comandos soportados
    * /list: Devolverá el número de usuarios conectados
    * /hello: El servidor nos devolverá el saludo
    * /date: Nos devolverá la fecha
  * Si no es ninguno de los comando especiales, muestra el mensaje "Comando no válido".

## Manual de Usuario
1. Abrir un terminal e introducir el comando:
   node tienda.js
Tras esto, se iniciará el servidor de la tienda LEGOLAND.

2. Abrir un navegador (preferiblemente Firefox) e introduce como URL una de las siguientes dos opciones:
 * 127.0.0.1:9090
 * localhost:9090

3. En la tienda se puede acceder a comprar los diferentes productos de 3 temáticas de LEGO:

  * Architecture
  * Creator
  * Creator

4. Haciendo click en cada temática se encuentran los distintos productos con sus precios. Se podrá volver a la página de inicio pulsando sobre el botón Inicio.

5. En cada producto se encuentra un carrito para añadir a la cesta pero aparecerá un 404 Not Found ya que el recurso no se encuentra disponible.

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