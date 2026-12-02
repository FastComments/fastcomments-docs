El widget de FastComments se carga únicamente en los dominios listados en la [página de configuración de dominios](https://fastcomments.com/auth/my-account/configure-domains) de tu cuenta. Añade cada dominio en el que se abra el sitio, incluidos los hostnames de producción, staging y vista previa.

#### URLs de vista previa

Una aplicación sin dominio principal se sirve en un subdominio `*.pressdns.com` en modo de vista previa, y todo el almacenamiento en caché está deshabilitado en las URLs de vista previa ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Para probar FastComments en una URL de vista previa, añade ese hostname en la página de configuración de dominios.

#### Sitios de staging

Un sitio de staging de Pagely es una aplicación separada con su propio dominio principal, típicamente un subdominio como `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Añade el dominio de staging en la página de configuración de dominios.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) copia tanto los archivos como la base de datos, por lo que un sitio de staging clonado desde producción conserva la configuración del plugin de FastComments. El sitio de staging utiliza entonces la misma cuenta de FastComments y carga los mismos hilos de comentarios que producción, porque el plugin identifica cada hilo por el ID de la entrada de WordPress. Los comentarios publicados en staging aparecen en el sitio de producción. Elimina los comentarios de prueba desde la página de moderación de FastComments después de las pruebas.

La base de datos copiada también contiene el token que conecta el plugin con FastComments, por lo que el sitio de staging ejecuta su propia sincronización de comentarios con la misma cuenta. Desactiva el plugin en staging cuando no se esté probando. Desactivarlo elimina el token de la base de datos de staging y detiene la sincronización allí. No cambia el sitio de producción.

#### Alias de dominio

Si el sitio responde en dominios adicionales añadidos en Atomic bajo la pestaña `Domains` de la aplicación ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), como `www.example.com`, añade también cada alias en la página de configuración de dominios.