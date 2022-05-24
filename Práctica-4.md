![](https://github.com/EstefaniaP/LTAW-Practicas/blob/main/P4/wiki/keyboard-4.jpg?raw=true)

# INDICE

* [Documentación Técnica](#Documentación-Técnica)
  * [Proceso Principal](#Proceso-Principal)
  * [Proceso Renderizado](#Proceso-Renderizado)
  * [Mejoras](#Mejoras)
* [Manual de Usuario](#Manual-de-Usuario)
* [Enlaces de interés](#Enlaces-de-interés)
* [Autor](#Autor)
* [Licencia](#Licencia)

# Documentación Técnica

En esta práctica se ha realizado un Chat con electron. Este proyecto está formado por los siguientes ficheros:
* **main.js**: Fichero servidor (Práctica P3: chat-server.js)
* **index.js**: Fichero que gestiona la interfaz gráfica
* **index.html**: Estructura a la interfaz gráfica
* **index.css**: Hoja de estilo a la interfaz gráfica
* **package.json y package-lock.js**: Contienen las dependencias de la aplicación
* **public** que es una carpeta donde se encuentran:
  * **chat-client.js** -> fichero que crea el usuario del chat
  * **chat.html** -> fichero con la información html del chat
  * **chat.css** -> Hoja de estilo creado de chat.html
  * **tonoMessenger.mp3** -> sonido para los mensajes

Esta aplicación consta de dos procesos:
* Proceso Principal
* Proceso Renderizado

## Proceso Principal
Se parte del chat-server.js de la práctica P3, en este proyecto renombrado como main.js. Este se encarga de arrancar la aplicación, lanzar los navegadores y gestionar los procesos de renderizado. 

Se deben importar nuevas dependencias:
  * electron
  * ip
  * process

Se crea variable (win) para ventana principal. Cuando electrón esté listo, creará un punto de entrada. Seguidamente
se crea la ventana principal dandole acceso al sistema. A continuación cargamos la interfaz gráfica en html (_índex.html_).
Se obtienen los elementos de la interfaz:

  * Versión node
  * Versión chrome
  * Versión electron
  * Arquitectura
  * Plataforma
  * Directorio
  * IP
  * Archivo chat.html para mostrar la url en la interfaz

Toda esta información se envía al proceso de renderizado el cual lo muestra en la interfaz gráfica.

## Proceso Renderizado
En el fichero index.js se cargan los módulos de electron y qrcode. Se recogen los valores enviados del proceso principal con el comando ipc.Renderer.on(). Con el comando toDataURL se genera un código QR de la url. Se envía un mensaje al proceso principal cada vez que se pulsa el botón mensaje de prueba con el comando ipcRenderer.invoke() apareciendo este en el cuadro de mensajes. 
En este proceso también se encuentra el fichero índex.html

## Mejoras
* Se muestra más información del sistema
* Código QR en la interfaz gráfica de conexión

# Manual de usuario

1. Abrir un terminal e instalar los siguientes paquetes:
    * npm i websocket
    * npm i express
    * npm i socket.io
    * npm i colors
    * npm i electron
    * npm i ip
    * npm i process
 

2. Para iniciar el servidor y que se muestre la aplicación electrón se ejecuta el siguiente comando:
   npm start 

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