Esta guía añade el widget de comentarios en vivo de FastComments a los artículos de un sitio construido con Pelican.

Pelican genera páginas estáticas y no almacena comentarios. Su tema por defecto, `notmyidea`, tiene soporte integrado para Disqus. Si tu sitio lo utiliza, consulta [Eliminar comentarios de Disqus](#pelican-remove-disqus).

El método de esta guía utiliza la configuración `THEME_TEMPLATES_OVERRIDES` de Pelican para extender la plantilla de artículos del tema desde una carpeta de tu proyecto. El tema instalado no se edita, por lo que el cambio se mantiene cuando el tema se actualiza.

Esta guía requiere una cuenta de FastComments. [Puedes crear una cuenta aquí.](https://fastcomments.com/auth/tenant-signup?packageId=flex)