Los comentarios del blog de HubSpot se activan o desactivan por blog en la configuración del blog. Desactívalos antes de agregar FastComments para que las publicaciones no muestren dos formularios de comentarios.

1. En tu cuenta de HubSpot, haz clic en el icono de configuración en la barra de navegación superior.
2. En la barra lateral izquierda, ve a `Content` > `Blog`.
3. Si la cuenta tiene más de un blog, selecciona el blog en el menú desplegable `Current view`.
4. Haz clic en la pestaña `Comments`.
5. Desactiva el interruptor `Turn on commenting`.
6. Haz clic en `Save`.

Editar la configuración del blog requiere el permiso de configuración del sitio web (Website settings) en HubSpot.

Las plantillas de publicaciones del blog de HubSpot generan el módulo de comentarios nativo dentro de un bloque `{% if group.allow_comments %}`, por lo que el formulario de comentarios nativo ya no se muestra una vez que los comentarios están desactivados para el blog.