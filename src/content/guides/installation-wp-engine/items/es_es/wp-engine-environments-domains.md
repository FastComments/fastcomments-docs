El widget de FastComments se carga solo en los dominios listados en la [página de configuración de dominios](https://fastcomments.com/auth/my-account/configure-domains) de tu cuenta. Añade todos los dominios en los que se abre el sitio.

#### Dominios de entornos

Un sitio de WP Engine puede tener entornos de Producción, Staging y Development. Cada entorno tiene un dominio predeterminado con el formato `environmentname.wpenginepowered.com` ([Manage Sites and Environments](https://wpengine.com/support/environments/)). Añade lo siguiente en la página de configuración de dominios:

- Los dominios personalizados del entorno de producción, como `example.com` y `www.example.com`.
- El dominio `environmentname.wpenginepowered.com` de cada entorno de staging o development donde el plugin esté activo.
- El dominio `environmentname.wpenginepowered.com` de producción, si el sitio se abre en ese dominio antes de apuntar un dominio personalizado a él.

#### Copia de entornos

Una copia realizada con `Push to` o `Pull from` en el User Portal incluye la base de datos cuando eliges `Full`, o `Custom` con las tablas de la base de datos seleccionadas ([Copy an Environment](https://wpengine.com/support/copy-site/)). La base de datos contiene la configuración del plugin de FastComments y el token que conecta el plugin con tu cuenta de FastComments. Un entorno de staging copiado desde producción carga los mismos hilos de comentarios que producción, porque el plugin identifica cada hilo por el ID de la entrada de WordPress.

Desde la versión 3.20.0, el plugin detecta que el sitio se ejecuta en una dirección diferente a la que estaba conectado. Deja de sincronizar comentarios y usuarios en ese entorno y muestra un aviso en el administrador de WordPress con tres opciones:

- `This is a copy`: la sincronización permanece desactivada y los comentarios son de solo lectura en este entorno. Usa esta opción para los entornos de staging y development.
- `The site moved`: la conexión se traslada a esta dirección y la sincronización se reanuda aquí. El sitio en la dirección antigua deja de sincronizar.
- `This is a new site`: el sitio se desconecta de FastComments y la configuración vuelve a empezar. Los comentarios en WordPress se conservan.

Hasta que un administrador elija, los visitantes de la copia aún pueden publicar comentarios, y esos comentarios aparecen en el sitio de producción. La excepción es un entorno donde WordPress informa de un tipo de entorno distinto de `production`. Allí los comentarios son de solo lectura antes de que se haga una elección. Elige `This is a copy` después de copiar producción a un entorno por primera vez.

Cambiar la dirección de WordPress del entorno de producción desde su dominio `environmentname.wpenginepowered.com` a un dominio personalizado después de que el plugin estuviera conectado también es un cambio de dirección. Los comentarios siguen funcionando en el entorno de producción mientras tanto. Elige `The site moved` para reanudar la sincronización.

Para mantener un entorno en pausa independientemente de su dirección, añade `define('FASTCOMMENTS_SAFE_MODE', true);` a su `wp-config.php`. La sincronización permanece desactivada y los comentarios son de solo lectura hasta que se elimine esa línea.

Las configuraciones de WP Engine, como las exclusiones de caché, no se copian entre entornos. Revisa el interruptor `Alternate cron` en cada entorno por separado.