Los sitios de Kinsta usan el instalador estándar de plugins de WordPress. MyKinsta puede actualizar, activar y desactivar plugins ya instalados, pero los plugins nuevos se instalan desde WordPress.

#### Instalar desde WordPress

1. Inicia sesión en el panel de WordPress del sitio.
2. Ve a `Plugins > Add New` y busca `FastComments`.
3. Haz clic en `Install Now` y luego en `Activate`.

El plugin también puede descargarse desde [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) y subirse con `Plugins > Add New > Upload Plugin`.

FastComments no está en la [lista de plugins prohibidos e incompatibles](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/) de Kinsta, por lo que Kinsta no bloquea su instalación.

#### Ejecutar la configuración

Haz clic en `FastComments` en la navegación izquierda de WordPress y sigue los pasos de configuración. La configuración crea o conecta tu cuenta de FastComments, pregunta si la cuenta está alojada en la UE y puede subir los comentarios existentes de WordPress. Los pasos se describen en la [guía de WordPress](/guide-installation-wordpress.html).

Ejecuta la configuración en el entorno en vivo, que contiene los comentarios actuales del sitio. Consulta `Staging Environments and Domains` antes de probar en un entorno de staging de Kinsta.

#### Requisitos de red

Todas las solicitudes realizadas por el plugin son peticiones HTTPS salientes desde el servidor de Kinsta a `fastcomments.com`, o a `eu.fastcomments.com` para cuentas de la UE. Las rutas REST del plugin bajo `/wp-json/fastcomments/v1/api/` son utilizadas por las páginas de administración del plugin y requieren un administrador. No se necesitan reglas de firewall de entrada ni cambios de configuración en Kinsta.