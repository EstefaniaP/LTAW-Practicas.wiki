![](https://github.com/EstefaniaP/LTAW-Practicas/blob/main/P2/wiki/keyboard-2.jpg?raw=true)

# INDICE

* [Documentación Técnica](#Documentación-Técnica)
  * [Front End](#Front-End)
  * [Back End](#Back-End)
* [Manual de Usuario](#Manual-de-Usuario)
* [Enlaces de interés](#Enlaces-de-interés)
* [Autor](#Autor)
* [Licencia](#Licencia)

## Documentación Técnica
### Front End
En diseño de software el front end es la parte del software que interactúa con los usuarios.

En nuestro caso, esta compuesta por varios documentos de HTML y hojas de estilo CSS. Concretamente:
* La página principal, llamada tienda.html y cuenta su propia hoja de estilo llamada tienda.css.
* En tienda.html, podemos ver que:
  * En la cabecera Head:
    * El formato de texto, en este caso UTF-8.
    * El título de la página.
    * El link con su hoja de estilo CSS.
    * Icono de favicon.

* En el cuerpo Body tenemos:
  * Imagen del logo
  * Barra para ir al inicio, descubrir y ayuda.
  * 3 temáticas LEGO (Architecture, Creator y Harry Potter), cada imagen vinculada a un documento HTML (architecture.html, creator-html y harrypotter.html) personalizado compartiendo la misma hoja de estilo CSS. Cada temática LEGO cuenta con 2 productos cada uno.
  * Botón de login para registrarse como usuario y poder realizar compras.
  * Enlaces a las distintas redes sociales de LEGO (Twitter, Facebook e Instragram)

### Back End

Este proyecto, esta compuesto por un único archivo de JavaScript llamado tienda.js , que lo ejecutaremos con node.js.

En este archivo nos encontraremos lo siguiente:
* Importación de los módulos a utilizar, http y fs.
* El puerto de escucha del servidor es el puerto 9090.
* Declaración de las constantes de la página principal, página de error, formularios para login, pedido y cesta. También se declaran bases de datos de json.
* Declaración de funciones para las cookies, tanto del usuario, del cesta y del total de productos añadidos a la cesta.
* Activación del servidor con server.listen(PUERTO).;

### Mejoras

* Registro con usuario y contraseña
* Tras realizar una compra se actualiza el control de stock de los productos

## Manual de Usuario
1. Instalar nodejs
2. Abrir un terminal e introducir el comando:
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

5. En cada producto se encuentra un botón de bolsa para añadir las compras a tu cesta pero previamente el usuario debe estar registrado.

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
En nuestro caso, esta compuesta por varios documentos de HTML y hojas de estilo CSS. Concretamente:
* La página principal, llamada tienda.html y cuenta su propia hoja de estilo llamada tienda.css.
* En tienda.html, podemos ver que:
  * En la cabecera Head:
    * El formato de texto, en este caso UTF-8.
    * El título de la página.
    * La compatibilidad con diferentes dispositivos.
    * El link con su hoja de estilo CSS.
    * Icono de favicon.

* En el cuerpo Body tenemos:
  * Imagen del logo
  * Barra para ir al inicio, descubrir y ayuda.
  * 3 temáticas LEGO (Architecture, Creator y Harry Potter), cada imagen vinculada a un documento HTML (architecture.html, creator-html y harrypotter.html) personalizado compartiendo la misma hoja de estilo CSS. Cada temática LEGO cuenta con 4 productos cada uno.
  * Enlaces a las distintas redes sociales de LEGO (Twitter, Facebook e Instragram)

### Back End

Este proyecto, esta compuesto por un único archivo de JavaScript llamado tienda.js, que lo ejecutaremos con node.js.

En este archivo nos encontraremos lo siguiente:
* Importación de los módulos a utilizar, http, fs y url.
* El puerto de escucha del servidor es el puerto 9090.
* Creación del servidor utilizando el módulo http, con el método createServer con una función de retrollamada, siendo req la solicitud y res la respuesta:
  * const server = http.createServer(function(req, res){}
* Dentro de la función de retrollamada, extraemos el recurso solicitado de la petición (req) con el método url, parseándolo y creando un objeto de url.
* Se crea una variable que será el fichero a devolver, y comprueba si la ruta del recurso solicitado es el elemento raíz.
* Del fichero a devolver, extraemos su extensión, par comprobar que tipo de dato es, y asignarle un tipo de mime.
* Haciendo uso del modulo fs y de su método readFyle con la función de retrollamada, se controla de si la página se ha encontrado, mostrando un mensaje de 200 OK. En caso contrario, mostrará el mensaje de 404 NOT FOUND usando res.writeHead().
* Devuelve el tipo de recurso solicitado en función de su mime, en el campo Content-Type de la cabecera, escribiendo los datos con res.write() y terminando con res.end()
* Activa el servidor, escuchando en el puerto definido
  * server.listen(PUERTO);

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