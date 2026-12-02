WP Engine almacena en caché las páginas durante 600 segundos (10 minutos) de forma predeterminada ([Manage Server and Browser Caching](https://wpengine.com/support/cache/)). El widget de FastComments se renderiza en el navegador del visitante: el HTML en caché contiene un elemento `<div id="fastcomments-widget">` y un script que se carga desde `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` para cuentas de la UE). Para los visitantes que no han iniciado sesión en WordPress, la configuración del widget en la página identifica solo la publicación, por lo que la misma página en caché puede servirse a todos ellos. Los comentarios nuevos aparecen sin necesidad de limpiar la caché.

#### Limpiar la caché después de la activación

Las páginas almacenadas en caché antes de que se activara el plugin todavía contienen la sección de comentarios anterior del tema hasta que expire su entrada en la caché. Para actualizarlas de inmediato, limpie la caché una vez después de finalizar la configuración de FastComments, utilizando cualquiera de los métodos de [Manage Server and Browser Caching](https://wpengine.com/support/cache/):

- Administración de WordPress: haga clic en la pestaña `WP Engine` en el menú principal, seleccione `Caching` y haga clic en `Clear All Caches`.
- User Portal: en la página `Sites`, haga clic en el nombre del entorno, seleccione `Cache` en el menú lateral (debajo de `Manage`) y elija `Clear all caches`.

`Clear All Caches` también purga la Edge Full Page Cache cuando está habilitada.

#### Usuarios conectados y SSO

Cuando la opción SSO del plugin está habilitada, cada página incluye un payload SSO para el usuario de WordPress que ha iniciado sesión. Las exclusiones de caché predeterminadas de WP Engine incluyen cualquier solicitud con una cookie cuyo nombre contenga `wordpress_` y tenga un valor establecido, lo cual cubre la cookie `wordpress_logged_in_`, y WP Engine indica que [las sesiones de usuarios conectados omiten la caché de páginas](https://wpengine.com/support/cookies-and-php-sessions/). Por lo tanto, una página que contiene el payload SSO de un usuario no se sirve a otro visitante.

La misma exclusión se aplica a las solicitudes de la API REST del plugin desde la página de configuración, que se envían con la cookie de inicio de sesión del administrador.

#### Edge Full Page Cache y el CDN

Edge Full Page Cache (EFPC) almacena en caché el HTML de las páginas en la red de WP Engine para los dominios en Global Edge Security o Advanced Network. La documentación de WP Engine indica que EFPC no respeta las exclusiones de cookies personalizadas, y que las páginas que generan contenido personalizado en PHP, como las páginas de plugins de membresía y LMS, pueden no funcionar correctamente con él. Si EFPC está habilitado para el dominio y el SSO de FastComments está activado, verifique que las páginas de usuarios conectados no se compartan: inicie sesión en WordPress y abra una publicación, luego abra la misma publicación en una ventana privada del navegador. El widget en la ventana privada no debe mostrarle como conectado.

El CDN de WP Engine sirve los recursos estáticos del sitio. El script de FastComments y las solicitudes de API del widget van a los servidores de FastComments, no al dominio del sitio, por lo que el CDN de WP Engine no los almacena en caché.