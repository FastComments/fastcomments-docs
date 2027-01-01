Ejecuta la configuración en el entorno de producción, porque su base de datos contiene los comentarios actuales del sitio.

En el administrador de WordPress, haz clic en `FastComments` en el menú. La configuración requiere un usuario con la capacidad `manage_options`, como un administrador. Pregunta si tu cuenta está en la UE, conecta el sitio a una cuenta de FastComments y puede subir los comentarios existentes de WordPress del sitio. Mantén abierta la página de configuración hasta que finalice la subida. Cada paso de la configuración está descrito en la [guía de WordPress](/guide-installation-wordpress.html).

Si el sitio aún no se ha lanzado, establece su dominio personalizado como dominio principal antes de ejecutar la configuración. El plugin registra la dirección del sitio cuando se conecta, y un cambio posterior de dirección pausa la sincronización hasta que un administrador la confirme. Consulta [Environments and Data Sync](#wordpress-vip-environments).

#### Comentarios nativos de WordPress

Una vez completada la configuración, el widget de FastComments se muestra en lugar de la sección de comentarios del tema. Las solicitudes a `wp-comments-post.php` y la creación de comentarios a través de la REST API de WordPress se rechazan con una respuesta `403`. Los comentarios se moderan en FastComments, y el elemento `Comments` del menú de administración de WordPress se reemplaza por `FastComments`.

Los plugins de spam que filtran el formulario de comentarios nativo de WordPress, como Akismet, no revisan los comentarios publicados a través de FastComments. FastComments tiene su propia [detección de spam](/guide-moderation.html#spam-detection).

Una entrada con `Allow comments` desactivado en WordPress muestra sus comentarios existentes como de solo lectura si el tema genera su plantilla de comentarios para esa entrada.