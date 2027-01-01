Esta guía añade el widget de comentarios en vivo de FastComments a un sitio Wagtail. El código del widget se coloca en una plantilla de Django que las plantillas de página incluyen, de modo que cada página de Wagtail obtiene su propio hilo de comentarios.

La función de comentarios incluida con Wagtail es para editores que trabajan en el panel de administración y no añade comentarios al sitio público. Consulte [Wagtail Admin Comments](#wagtail-admin-comments).

La instalación requiere acceso a las plantillas del proyecto. La configuración opcional por página también requiere un cambio en el modelo de página y una migración de base de datos.

Esta guía requiere una cuenta de FastComments. [Puede crear una cuenta aquí.](https://fastcomments.com/auth/tenant-signup?packageId=flex)