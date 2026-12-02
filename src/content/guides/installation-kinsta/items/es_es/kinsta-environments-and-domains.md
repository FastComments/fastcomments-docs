#### Dominios de Kinsta

FastComments solo se carga en los dominios que están listados en la [página de configuración de dominios](https://fastcomments.com/auth/my-account/configure-domains) de tu cuenta. Añade cada dominio desde el que se sirve el sitio:

- El dominio personalizado del sitio, por ejemplo `example.com`.
- El dominio temporal, `sitename.kinsta.cloud`, si los visitantes o testers lo utilizan. Está listado en MyKinsta en la página `Domains` del sitio.
- Los dominios de entornos de staging, si pruebas FastComments en staging. Los entornos de staging estándar utilizan `stg-sitename-environmentname.kinsta.cloud` y los entornos de staging premium utilizan `env-sitename-environmentname.kinsta.cloud`. Los entornos de staging más antiguos pueden utilizar `staging-sitename.kinsta.cloud`.

#### Entornos de Staging

Un entorno de staging de Kinsta es una copia del sitio en vivo. La caché de página completa de Kinsta está deshabilitada en staging por defecto, y los trabajos cron del servidor del entorno en vivo no están activos en staging ([Documentación de Kinsta: Entornos de Staging](https://kinsta.com/docs/wordpress-hosting/staging-environment/)).

Cuando se crea un entorno de staging a partir de un sitio en vivo que ya ejecuta FastComments, la base de datos copiada incluye la configuración del plugin y el token que lo conecta a tu cuenta de FastComments.

El plugin identifica el hilo de comentarios de una publicación por su ID de publicación, no por dominio. Una publicación en una copia de staging del sitio muestra el mismo hilo de comentarios que la publicación en vivo, y los comentarios publicados en staging aparecen en vivo. Elimina los comentarios de prueba en el panel de moderación de FastComments.

El token copiado permite que el sitio de staging ejecute su propia sincronización de comentarios con la misma cuenta. Desactiva el plugin en staging cuando no se esté probando. Desactivarlo elimina el token de la base de datos de staging y detiene la sincronización allí. No cambia el sitio en vivo.

#### Enviando Staging a Producción

Kinsta puede enviar archivos, la base de datos, o ambos, desde staging a producción. Enviar la base de datos reemplaza la base de datos en vivo, y los comentarios y otros cambios realizados en el sitio en vivo desde que se creó el entorno de staging se pierden.

Para mover el plugin de FastComments de staging a producción, envía solo `Files`, luego activa el plugin y ejecuta la configuración de FastComments en el sitio en vivo. Ejecutar la configuración en producción sube los comentarios actuales del sitio en vivo.