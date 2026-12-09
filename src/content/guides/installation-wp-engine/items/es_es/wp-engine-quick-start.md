1. En el administrador de WordPress del entorno de WP Engine, ve a `Plugins > Add Plugin`, busca `FastComments`, luego instala y activa el plugin.
2. Haz clic en `FastComments` en el menú de administración y completa la configuración.
3. Añade el dominio del sitio, y el dominio `environmentname.wpenginepowered.com` de cualquier entorno en el que hagas pruebas, en la [página de configuración de dominios](https://fastcomments.com/auth/my-account/configure-domains).
4. Limpia la caché de la página desde `WP Engine > Caching > Clear All Caches` en el administrador de WordPress para que las páginas en caché carguen el widget.
5. Elige cómo se aprueban los comentarios y cómo se gestiona el spam en la página [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings).
6. Añade a las personas que revisan los comentarios en la página [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators).
7. En el User Portal de WP Engine, activa `Alternate cron` en la página `Utilities` del entorno para que la sincronización de comentarios se ejecute según lo programado.