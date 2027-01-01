Una aplicación de WordPress VIP tiene un entorno de producción y puede tener entornos que no son de producción. Cada nuevo entorno tiene un dominio de conveniencia, un subdominio de `go-vip.net` o `go-vip.co`. Un entorno que no es de producción puede mantener su dominio de conveniencia o usar un dominio personalizado. Un entorno de producción debe tener un dominio personalizado para ser lanzado ([Convenience domain](https://docs.wpvip.com/domains/convenience-domains/)).

#### Sincronización de datos

Una sincronización de datos copia la base de datos completa de un entorno a otro y reemplaza los dominios del entorno de origen por los del destino ([Data sync between environments](https://docs.wpvip.com/databases/data-sync-between-environments/)). La base de datos contiene la configuración del plugin FastComments y el token que conecta el plugin con tu cuenta de FastComments. Un entorno sincronizado desde producción carga los mismos hilos de comentarios que producción, porque el plugin identifica cada hilo por el ID de la entrada de WordPress.

Desde la versión 3.20.0, el plugin detecta que el sitio se ejecuta en una dirección diferente a la que estaba conectado. Esta detección no se ve afectada por el reemplazo de dominios. El plugin deja de sincronizar comentarios y usuarios en ese entorno y muestra un aviso en el administrador de WordPress con tres opciones:

- `This is a copy`: la sincronización permanece desactivada y los comentarios son de solo lectura en este entorno. Usa esta opción para entornos que no son de producción.
- `The site moved`: la conexión se traslada a esta dirección y la sincronización se reanuda aquí. El sitio en la dirección antigua deja de sincronizar.
- `This is a new site`: el sitio se desconecta de FastComments y la configuración comienza de nuevo. Los comentarios en WordPress se conservan.

Antes de elegir una opción, los comentarios son de solo lectura en los entornos que no son de producción. `wp_get_environment_type()` devuelve `development`, `staging` o `local` allí, y el plugin hace que los comentarios sean de solo lectura en una dirección cambiada en cualquier tipo de entorno distinto de `production`.

La elección se guarda en la base de datos del entorno. La siguiente sincronización de datos desde producción la sobrescribe, y el aviso aparece de nuevo.

#### Mantener los entornos que no son de producción como de solo lectura

Para pausar FastComments en todos los entornos que no son de producción sin tener que elegir después de cada sincronización de datos, define `FASTCOMMENTS_SAFE_MODE` en `/vip-config/vip-config.php`:

[inline-code-attrs-start title = '/vip-config/vip-config.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( defined( 'VIP_GO_APP_ENVIRONMENT' ) && 'production' !== VIP_GO_APP_ENVIRONMENT ) {
    define( 'FASTCOMMENTS_SAFE_MODE', true );
}
[inline-code-end]

Con esta constante establecida en `true`, la sincronización está desactivada, los comentarios existentes se muestran como de solo lectura y el aviso no es necesario. La configuración de FastComments no puede completarse en un entorno donde la constante sea `true`.

#### Probar la publicación en un entorno que no es de producción

Para probar la publicación de comentarios, deja `FASTCOMMENTS_SAFE_MODE` sin definir en ese entorno. Si su base de datos fue copiada de un entorno de producción conectado, elige `This is a new site`. Luego ejecuta la configuración y conecta el entorno a una cuenta de FastComments separada, para que los comentarios de prueba no se añadan a los hilos de comentarios de producción.

#### Lanzamiento de un sitio

Establecer un dominio personalizado como dominio principal en el VIP Dashboard reemplaza el dominio de conveniencia en la base de datos. Si el plugin estaba conectado mientras el entorno de producción usaba su dominio de conveniencia, esto es un cambio de dirección. Los visitantes aún pueden publicar comentarios en el entorno de producción, pero la sincronización está en pausa. Elige `The site moved` en el administrador de WordPress para reanudarla.