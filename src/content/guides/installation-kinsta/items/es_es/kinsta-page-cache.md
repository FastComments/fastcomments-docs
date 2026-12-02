Kinsta almacena en caché páginas completas a nivel de servidor y, cuando Edge Caching está habilitado, en la red de Cloudflare. FastComments funciona con ambas cachés sin exclusiones ni reglas de caché.

#### Visitantes anónimos

El plugin genera un elemento `<div id="fastcomments-widget">` y un script que se carga desde `cdn.fastcomments.com` y llama a `FastCommentsUI`. Los comentarios se cargan en el navegador del visitante, no se renderizan en el HTML. Para los visitantes que no han iniciado sesión en WordPress, la configuración del widget en la página identifica únicamente la publicación, por lo que la misma página en caché puede servirse a todos ellos. Los comentarios nuevos aparecen sin necesidad de limpiar la caché.

#### Usuarios conectados y SSO

Cuando SSO está habilitado en el plugin, el HTML de la página contiene el payload SSO del usuario de WordPress conectado. Kinsta no sirve páginas en caché a usuarios conectados:

- La caché del servidor de Kinsta detecta las cookies de sesión de WordPress y omite la caché para esas solicitudes ([Kinsta: WordPress cookies and PHP sessions](https://kinsta.com/blog/wordpress-cookies-php-sessions/)).
- Edge Caching omite la caché siempre que un usuario haya iniciado sesión ([Kinsta Docs: Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)).

Por lo tanto, el payload SSO de un usuario nunca se almacena en una página en caché ni se sirve a otro visitante. La configuración de SSO se describe en la [guía de WordPress](/guide-installation-wordpress.html).

#### Limpiar la caché

Limpie la caché después de instalar, configurar o eliminar el plugin, para que las páginas en caché reflejen el cambio. Las páginas en caché caducan después de 24 horas por defecto.

- En MyKinsta, vaya a `Sites > sitename > Caching > Server Caching` y haga clic en `Clear cache`. Si Edge Caching está habilitado, límpiela también en `Caching > Edge Caching`, lo que limpia solo la caché de borde.
- En el panel de WordPress, haga clic en `Clear Caches` en la barra de herramientas de administración, o use la página `Kinsta Cache` en la navegación lateral. Ambos son proporcionados por el plugin MU de Kinsta, que Kinsta instala en sus sitios.
- Con WP-CLI a través de SSH, ejecute `wp kinsta cache purge --all`.

Las personalizaciones del widget realizadas en el panel de FastComments no requieren limpiar la caché, porque el widget las carga en el navegador.