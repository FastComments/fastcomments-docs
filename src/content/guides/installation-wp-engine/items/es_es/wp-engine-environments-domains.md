El widget de FastComments se carga solo en los dominios listados en la [página de configuración de dominios](https://fastcomments.com/auth/my-account/configure-domains) de tu cuenta. Añade cada dominio en el que se abra el sitio.

#### Dominios de entornos

Un sitio de WP Engine puede tener entornos de Producción, Staging y Desarrollo. Cada entorno tiene un dominio predeterminado con el formato `environmentname.wpenginepowered.com` ([Gestionar sitios y entornos](https://wpengine.com/support/environments/)). Añade lo siguiente en la página de configuración de dominios:

- Los dominios personalizados del entorno de producción, como `example.com` y `www.example.com`.
- El dominio `environmentname.wpenginepowered.com` de cada entorno de staging o desarrollo donde el plugin esté activo.
- El dominio `environmentname.wpenginepowered.com` de producción, si el sitio se abre en ese dominio antes de apuntar un dominio personalizado a él.

#### Copia de entornos

Una copia realizada con `Push to` o `Pull from` en el User Portal incluye la base de datos cuando eliges `Full`, o `Custom` con las tablas de la base de datos seleccionadas ([Copiar un entorno](https://wpengine.com/support/copy-site/)). La base de datos contiene la configuración del plugin de FastComments, por lo que un entorno de staging copiado desde producción usa la misma cuenta de FastComments y carga los mismos hilos de comentarios que producción, ya que el plugin identifica cada hilo por el ID de la entrada de WordPress. Los comentarios publicados en staging aparecen en el sitio de producción. Elimina los comentarios de prueba de la página de moderación de FastComments después de las pruebas.

La base de datos copiada también contiene el token que conecta el plugin con FastComments, por lo que la copia realiza su propia sincronización de comentarios con la misma cuenta. Desactiva el plugin en los entornos de staging y desarrollo cuando no se estén probando. Desactivarlo elimina el token de la base de datos de ese entorno y detiene la sincronización allí. No cambia el sitio de producción.

Las configuraciones de WP Engine, como las exclusiones de caché, no se copian entre entornos. Revisa el interruptor `Alternate cron` en cada entorno por separado.