WordPress VIP recomienda activar los plugins en el código. Un plugin que no está activado en el código puede activarse en la pantalla `Plugins` del administrador de WordPress.

#### Activar en el Código

Añade la siguiente línea a `/client-mu-plugins/plugin-loader.php` y haz commit en la misma rama que el plugin:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

Se requiere la ruta al archivo principal. `wpcom_vip_load_plugin( 'fastcomments' )` busca `fastcomments/fastcomments.php` o `fastcomments/plugin.php`, y el plugin no tiene ninguno de esos archivos.

Después del despliegue, la pantalla `Plugins` muestra FastComments como habilitado vía código, sin los enlaces `Activate` y `Deactivate`.

Los hooks de activación no se ejecutan para los plugins activados en el código ([Activar un plugin mediante código](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). El plugin de FastComments no depende de su hook de activación. Crea sus tablas de base de datos y programa su evento de sincronización en la primera petición de WordPress después de cargarse, por lo que no tiene que activarse primero en la pantalla `Plugins`.

#### Activar en la Pantalla Plugins

Sin la línea en `plugin-loader.php`, ve a `Plugins` en el administrador de WordPress de cada entorno y haz clic en `Activate` bajo FastComments. Esta activación se guarda en la base de datos del entorno, por lo que una sincronización de datos desde otro entorno la sobrescribe.

#### Multisitio

Un plugin cargado con `wpcom_vip_load_plugin()` está activo en todos los sitios de una red multisitio. Cada sitio se conecta a FastComments por separado, y un sitio no contacta con FastComments hasta que un administrador abre la configuración de FastComments en él. Los sitios que no están conectados mantienen el sistema de comentarios de WordPress.

Para cargar el plugin solo en sitios seleccionados, comprueba el ID del sitio:

[inline-code-attrs-start title = 'Cargar el Plugin en Sitios Seleccionados de la Red'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]