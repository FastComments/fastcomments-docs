En el administrador de WordPress, ve a `Plugins > Add Plugin`, busca `FastComments`, haz clic en `Install Now` y luego en `Activate`. El plugin también puede descargarse desde [wordpress.org](https://wordpress.org/plugins/fastcomments/) y subirse con `Plugins > Add Plugin > Upload Plugin`.

Después de la activación, haz clic en `FastComments` en el menú de administración. La configuración pregunta si tu cuenta está en la UE, conecta el sitio a una cuenta de FastComments y puede subir los comentarios existentes de WordPress del sitio. Mantén abierta la página de configuración hasta que finalice la subida. Cada paso de la configuración, así como la moderación, las notificaciones y el SSO, se describen en la [guía de WordPress](/guide-installation-wordpress.html).

#### Políticas de plugins de WP Engine

FastComments no está en la [lista de plugins no permitidos](https://wpengine.com/support/disallowed-plugins/) de WP Engine. WP Engine indica que esta lista es la única fuente de verdad sobre los plugins no permitidos.

#### Requisitos de red

Toda la comunicación entre el plugin y FastComments es HTTPS saliente desde el servidor de WordPress hacia `fastcomments.com`, o `eu.fastcomments.com` para cuentas de la UE. Los comentarios se sincronizan de vuelta a WordPress mediante el sondeo de FastComments por parte del servidor de WordPress, por lo que FastComments no abre conexiones entrantes hacia el sitio.

La página de configuración del plugin llama a rutas de la API REST solo para administradores en el sitio bajo `/wp-json/fastcomments/v1/api/`, solicitadas como `/index.php?rest_route=/fastcomments/v1/api/...`. Estas rutas solo aceptan solicitudes de administradores con sesión iniciada.