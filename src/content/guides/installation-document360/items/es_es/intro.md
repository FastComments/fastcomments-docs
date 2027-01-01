Esta guía añade el widget de comentarios en vivo de FastComments a los artículos de un sitio de base de conocimientos de Document360, utilizando la configuración de JavaScript personalizado del sitio.

Un sitio de base de conocimientos de Document360 es una aplicación de una sola página. Cuando un lector abre otro artículo, solo se reemplaza el contenido del artículo y la página no se recarga. El código de esta guía se ejecuta en el evento `articleload` de Document360, de modo que cada artículo muestra su propio hilo de comentarios.

Añadir JavaScript personalizado requiere una cuenta de usuario con acceso de nivel administrador al portal de la base de conocimientos.

Document360 tiene integraciones integradas para los sistemas de comentarios Disqus y Commento. Si alguno de ellos está habilitado, desactívelo como se describe en [Paso 1](#document360-turn-off-existing-comments).

Esta guía requiere una cuenta de FastComments. [Puede crear una cuenta aquí.](https://fastcomments.com/auth/tenant-signup?packageId=flex)