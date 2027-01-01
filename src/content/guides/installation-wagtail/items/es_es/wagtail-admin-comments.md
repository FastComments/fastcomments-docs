Wagtail incluye una función de comentarios en el editor de páginas. Los editores la utilizan para dejar notas en los campos de una página y responderse entre sí en el panel de administración. Estos comentarios no se muestran a los visitantes del sitio y no están relacionados con FastComments. Ambos pueden usarse en el mismo sitio.

Los comentarios de administración están habilitados por defecto. Se controlan mediante una configuración de Django:

[inline-code-attrs-start title = 'Desactivar los comentarios de administración de Wagtail'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

Esta configuración no tiene ningún efecto sobre el widget de FastComments. Los comentarios de FastComments se moderan en tu [cuenta de FastComments](https://fastcomments.com/auth/my-account), no en el panel de administración de Wagtail.