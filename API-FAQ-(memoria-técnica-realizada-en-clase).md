 <p align="justify">Siempre debemos dedicar un tiempo en pensar características que queremos añadir y cuál va a ser el mejor diseño para hacer una app fácil de utilizar. Trabajando con unos requisitos propios ya que en nuestro caso no hay ningún cliente detrás, pensamos que siempre merece la pena evitar ir directamente a tirar líneas de código y pensar tranquilamente que es lo que se quiere conseguir.


Por eso las preguntas que nos hicimos fueron las siguientes:

* La manera de capturar fotos y vídeos
* Ser capaces de seleccionar los usuarios (en este caso amigos) a los que enviaremos las fotos y los vídeos
* Un sitio en la nube donde guardar las fotos y vídeos (back end)
* Una forma para ver los mensajes que nos envíen en un buzón

Existen distintas maneras de organizar estas secciones en nuestra app:

* Ponerlas en pestañas 
* Añadir botones en el action bar mediante iconos
* Utilizar un menú de navegación que se muestre y oculte a un lado (Navigation Drawer)

Existen guías de diseño en la documentación de [android](http://developer.android.com/intl/es/index.html) sobre cuándo y cómo usar cada uno de estos elementos.
En nuestra app vamos a añadir dos pestañas, una para el buzón y otra para los amigos. Después añadiremos un botón de cámara en el action bar que lance la cámara de fotos. 
Hay otra cosa importante, es cómo añadir usuarios, así que necesitaremos pantallas para permitir a los usuarios registrarse y loguearse en nuestra app. Un patrón de diseño muy común utilizado en este caso, es mostrar el usuario una ventana de logueo, y si no tiene aún una cuenta, mostrarle otra ventana donde pueda registrarse.</p>