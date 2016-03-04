 <p align="justify">En este espacio se verá de una forma general como va el desarrollo de la aplicación Wave.

Teniendo en cuenta el tiempo empleado en el proyecto, la parte funcional que se ha desarrollado en esta app es la siguiente:

* Pantalla Logueo
* Pantalla Registro
* Personalización de las pantallas de login y signup
* Elección de nombre, diseño de logo y elección de paleta de colores e iconos
* Instalación de SDK Parse
* Comprobación campos ventana registro
* Comprobación campos ventana logueo
* Registro de nuevos usuarios mediante Parse
* Loquearse en la aplicación mediante Parse
* Personalización del ActionBar/ToolBar
* Se ha añadido un menú con la opción cerrar sesión
* Se ha añadido un indicador de progreso
* Se han añadido iconos a las pestañas Inbox/Friends
* Creación del fragmento mostrar amigos
* Creación de consulta para obtener usuarios de Parse y mostrarlos
* Selección de amigos de la lista y guardar las relaciones en Parse
* Eliminar amigos de Parse
* Personalización de la lista de amigos
* Se ha añadido un botón de cámara en el Action Bar
* Personalizar fragmentos de Action Bar Tabs (with ViewPager)
* Fragmento mostrar mensajes
* Personalizar GridView Amigos
* Sincronizar con Gravatar
* Crear una ventana de diálogo con las opciones
* Realizar fotos mediante intents
* Guardar fotos en el móvil
* Realizar vídeos mediante intents
* Seleccionar imágenes del móvil
* Seleccionar vídeos del móvil
* Enviar mensajes de texto sin destruir
* Guardar en Parse offline o Sqlite los mensajes
* Seleccionar destinatarios de una foto, vídeo o mensaje
* Añadir un botón enviar
* Crear mensaje de Parse
* Añadir información al mensaje de Parse
* Enviar el mensaje a Parse
* Obtener mensajes de nuestro amigos
* Personalizar ListView del Inbox

Ahora mostraremos partes interesantes de nuestro código:

* Animación botón
<p><img src="https://cloud.githubusercontent.com/assets/12414265/12797068/7653bad4-cac2-11e5-949e-20e15cb23775.PNG"></p>

* Transición de pantalla a Main (por ejemplo)
<p><img src="https://cloud.githubusercontent.com/assets/12414265/12797072/78c853ce-cac2-11e5-80df-85dabfd64712.PNG"></p>

* Transición de pantalla de login a sign up
<p><img src="https://cloud.githubusercontent.com/assets/12414265/12797074/7b312b2c-cac2-11e5-8258-302f201c91df.PNG"></p>

* Esta es una actividad que contiene un fragmento que muestra los amigos en la aplicación
<p><img src="https://cloud.githubusercontent.com/assets/12414265/12797065/7395c58a-cac2-11e5-92c2-d2547bb9a813.PNG"></p>

* En el método on resume tenemos la carga de los usuarios que pueden ser añadidos como amigos en la aplicación, de este modo es actualizable en caso de que se registren nuevos usuarios no tendremos que salir de la app para que se actualice la lista. Carga la lista de usuarios desde parse y crea las relaciones entre amigos.
<p><img src="https://cloud.githubusercontent.com/assets/12414265/12797060/70ea010c-cac2-11e5-9721-30989f58243a.PNG"></p>

Para cambiar la letra de nuestra app:
* http://www.fontfabric.com/

Luego creamos la carpeta "assets" dentro de "main" y colocamos los ttf/otf de las fuentes y finalmente en el JAVA creamos los objetos y aplicamos la fuente:
<p><img src="https://cloud.githubusercontent.com/assets/12414265/12797029/5636573e-cac2-11e5-956d-595dfbba1de9.PNG"></p>

Los colores elegidos para este proyecto son:
* azul: #00bbff
* rosa: ff80c0ff

Para el logo y los fondos de pantalla además se añadieron los siguientes manteniendo la consistencia de los colores principales:
* azul intermedio: #0099ccff
* azul oscuro:  #004d66ff
* nube: #ffe5f2ff
* cielo: #ffe7cc5d

En lo referido a enviar mensajes, fotos y vídeos se hace mediante parse.

Para los contactos cambiamos el ListView que pusimos de inicio y lo convertimos a GridView sincronizándolo con Gravatar:
* https://github.com/Br3fr0zen/AppWave/blob/master/app/src/main/java/com/javierbravo/yep/MD5Util.java

Para ver más a fondo el código os dejamos el enlace al código de Wave:
* https://github.com/Br3fr0zen/AppWave

Por último también se le ha añdido el idioma español y la versión para tablets.

**Mecanismo de recopilación de información sobre la creación de aplicaciones móviles y diseño**

* [Progress Bar](https://github.com/wasabeef/awesome-android-ui/blob/master/pages/Progress.md)
* [Colores](http://www.w3schools.com/colors/colors_picker.asp)
* [Around Icons](https://www.google.com/design/spec/style/icons.html)
* [Platform versions and densities](http://developer.android.com/intl/es/about/dashboards/index.html)
* [Android Asset Studio](https://romannurik.github.io/AndroidAssetStudio/index.html)
* [ActionBar and ToolBar](http://www.sgoliver.net/blog/actionbar-appbar-toolbars-en-android-i/)
* [Material Palette](http://www.materialpalette.com/)
* [Mobile Patterns](http://www.mobile-patterns.com/)
* [Supporting multiple screens and more detailed info](http://developer.android.com/intl/es/guide/practices/screens_support.html)
* [Customize controls > buttons with selectors](http://developer.android.com/intl/es/guide/topics/ui/controls/button.html)
* [Iconion](http://iconion.com/es/)


**Metodología Scrum**

En cuanto a la metodología seguida estamos utilizando [Waffle](https://waffle.io/Br3fr0zen/AppWave) alternándolo con el [Pair programming](https://es.wikipedia.org/wiki/Programaci%C3%B3n_en_pareja)

<p><img src="https://cloud.githubusercontent.com/assets/12414265/12800182/8088f7ba-cad3-11e5-8e27-4125b450cfb8.PNG"></p>


</p>