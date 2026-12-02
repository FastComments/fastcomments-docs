El CDN Global de Pantheon almacena en caché páginas completas. FastComments funciona con él sin reglas de caché ni exclusiones, tanto en WordPress como en Drupal.

#### Visitantes anónimos

El plugin de WordPress y el módulo de Drupal generan un elemento contenedor y un script que se carga desde `cdn.fastcomments.com` y llama a `FastCommentsUI`. Los comentarios se cargan en el navegador del visitante, no se renderizan en el HTML. La configuración del widget en la página es la misma para todos los visitantes anónimos de una página, por lo que las páginas en caché son correctas para todos los visitantes anónimos, y los comentarios nuevos aparecen sin necesidad de limpiar la caché.

El módulo de Drupal también añade el contexto de caché `user` y la etiqueta de caché `config:fastcomments.settings` a su salida, por lo que la caché de renderizado de Drupal varía el widget por usuario y lo invalida cuando se guardan las configuraciones del módulo.

#### Usuarios autenticados y SSO

Con SSO habilitado, el HTML de la página contiene el payload SSO del usuario autenticado. El CDN Global no almacena en caché las solicitudes que llevan una cookie de sesión. La lista de patrones de cookies que rompen la caché de Pantheon incluye ([Documentación de Pantheon: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`, que coincide con las cookies de sesión `SESS` y `SSESS` de Drupal.
- `wordpress[A-Za-z0-9_]*`, que coincide con la cookie `wordpress_logged_in_` de WordPress.

Las solicitudes de usuarios autenticados omiten la caché, por lo que un payload SSO nunca se almacena en una página en caché ni se sirve a otro visitante. La lista de cookies la establece Pantheon para toda la plataforma y no puede modificarse por sitio.

#### Limpiar la caché

Limpie la caché de un entorno después de habilitar, configurar o eliminar FastComments en él:

- En el Site Dashboard, abra el entorno y haga clic en `Clear Caches`. Esto limpia las cachés del entorno y el CDN Global.
- Con Terminus:

[inline-code-attrs-start title = 'Limpiar la caché del entorno Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

Al desplegar en Live desde el panel, la opción `Clear Caches` limpia la caché como parte del despliegue. Las personalizaciones del widget realizadas en el panel de FastComments no requieren limpiar la caché, porque el widget las carga en el navegador.