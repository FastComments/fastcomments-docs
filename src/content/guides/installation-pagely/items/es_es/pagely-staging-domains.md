El widget de FastComments se carga únicamente en los dominios listados en la [página de configuración de dominios](https://fastcomments.com/auth/my-account/configure-domains) de tu cuenta. Añade todos los dominios en los que se abre el sitio, incluidos los hostnames de producción, staging y vista previa.

#### URLs de vista previa

Una aplicación sin dominio principal se sirve en un subdominio `*.pressdns.com` en modo de vista previa, y todo el almacenamiento en caché está deshabilitado en las URLs de vista previa ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Para probar FastComments en una URL de vista previa, añade ese hostname en la página de configuración de dominios.

#### Sitios de staging

Un sitio de staging de Pagely es una aplicación separada con su propio dominio principal, típicamente un subdominio como `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Añade el dominio de staging en la página de configuración de dominios.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) copia tanto los archivos como la base de datos, por lo que un sitio de staging clonado desde producción conserva la configuración del plugin de FastComments y el token que conecta el plugin con tu cuenta de FastComments. El sitio de staging carga los mismos hilos de comentarios que producción, porque el plugin identifica cada hilo por el ID de la entrada de WordPress.

Desde la versión 3.20.0, el plugin detecta que el sitio se ejecuta en una dirección diferente a aquella en la que fue conectado. Deja de sincronizar comentarios y usuarios en ese sitio y muestra un aviso en el administrador de WordPress con tres opciones:

- `This is a copy`: la sincronización permanece desactivada y los comentarios son de solo lectura en este sitio. Usa esta opción para un sitio de staging.
- `The site moved`: la conexión se traslada a esta dirección y la sincronización se reanuda aquí. El sitio en la dirección antigua deja de sincronizar.
- `This is a new site`: el sitio se desconecta de FastComments y la configuración comienza de nuevo. Los comentarios en WordPress se conservan.

Hasta que un administrador elija, los visitantes del sitio de staging aún pueden publicar comentarios, y esos comentarios aparecen en el sitio de producción. La excepción es un sitio donde WordPress informa de un tipo de entorno distinto de `production`. Allí los comentarios son de solo lectura antes de que se tome una decisión. Elige `This is a copy` después de cada clonación a una nueva dirección de staging.

Para mantener un sitio en pausa independientemente de su dirección, añade `define('FASTCOMMENTS_SAFE_MODE', true);` a su `wp-config.php`. La sincronización permanece desactivada y los comentarios son de solo lectura hasta que se elimine esa línea.

#### Alias de dominio

Si el sitio responde en dominios adicionales añadidos en Atomic en la pestaña `Domains` de la aplicación ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), como `www.example.com`, añade también cada alias en la página de configuración de dominios.