El plugin copia los comentarios nuevos, las ediciones y las eliminaciones de FastComments a la base de datos de WordPress mediante un evento de WP-Cron, `fastcomments_cron_hook`. El intervalo se configura con `Sync Interval` en `Advanced Settings` en la página del plugin de FastComments: cada 24 horas (el valor predeterminado), cada hora, cada 15 minutos o cada 5 minutos. Una importación inicial grande de comentarios también continúa en segundo plano mediante eventos de WP-Cron únicos.

#### Comportamiento predeterminado de WP-Cron

Por defecto, WP-Cron comprueba los eventos pendientes cuando se carga una página, por lo que los eventos solo se ejecutan cuando el sitio recibe tráfico. WP Engine documenta el bajo tráfico como la razón más común por la que un evento pierde su hora programada ([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/)). Las vistas de página servidas desde la caché de páginas no son procesadas por PHP y no activan WP-Cron, por lo que en un sitio donde la mayor parte del tráfico anónimo está en caché, la sincronización de FastComments puede ejecutarse más tarde que el intervalo seleccionado.

#### Habilitación de Alternate Cron

Alternate Cron de WP Engine es un servicio en el servidor que solicita `wp-cron.php` cada minuto y ejecuta los eventos pendientes. Habilítelo en cada entorno donde el plugin esté activo:

1. En el WP Engine User Portal, vaya a la página `Sites` y seleccione el entorno.
2. Haga clic en `Utilities` en el menú de la izquierda. Es posible que deba expandir el menú desplegable `Advanced`.
3. Active el interruptor `Alternate cron`.

Alternate Cron establece `define( 'DISABLE_WP_CRON', true );` en el `wp-config.php` del entorno. Añadir esa línea manualmente no habilita Alternate Cron.

Alternate Cron funciona con la protección por contraseña de WP Engine. No funciona en entornos protegidos con otros métodos, como la autenticación básica, porque `wp-cron.php` debe seguir siendo accesible públicamente. WP-Cron tampoco funciona en sitios detrás de autenticación básica.

#### Comprobación del evento de sincronización

Por SSH, liste el evento de sincronización y su próxima hora de ejecución con WP-CLI, o ejecútelo de inmediato:

[inline-code-attrs-start title = 'Comprobar el evento de sincronización de FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

También se puede iniciar una sincronización desde la página del plugin de FastComments con `Manually Sync`.