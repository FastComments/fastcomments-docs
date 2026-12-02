En el administrador de WordPress, ve a `Plugins > Add Plugin`, busca `FastComments`, haz clic en `Install Now` y luego en `Activate`. El plugin también puede descargarse desde [wordpress.org](https://wordpress.org/plugins/fastcomments/) y subirse con `Plugins > Add Plugin > Upload Plugin`.

Después de la activación, haz clic en `FastComments` en el menú de administración. La configuración pregunta si tu cuenta está en la UE, conecta el sitio a una cuenta de FastComments y puede subir los comentarios existentes de WordPress del sitio. Mantén abierta la página de configuración hasta que finalice la subida. Cada paso de la configuración, así como la moderación, las notificaciones y el SSO, se describen en la [guía de WordPress](/guide-installation-wordpress.html).

#### Políticas de plugins de Pagely

FastComments no está en la [lista de plugins no permitidos](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed) de Pagely.

Pagely [actualiza los plugins de WordPress automáticamente](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), por lo que las nuevas versiones del plugin de FastComments se instalan sin actualizaciones manuales.

#### Requisitos de red

Toda la comunicación entre el plugin y FastComments es HTTPS saliente desde el servidor de WordPress hacia `fastcomments.com`, o `eu.fastcomments.com` para cuentas de la UE. Los comentarios se sincronizan de vuelta a WordPress mediante el sondeo de FastComments por parte del servidor de WordPress, por lo que FastComments no abre conexiones entrantes hacia el sitio. Pagely requiere un ticket de soporte y una entrada en la lista de permitidos de IP en su WAF solo para [conexiones entrantes desde sistemas externos](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), por lo que no es necesario solicitar soporte a Pagely para FastComments.