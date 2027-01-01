Para permitir que los editores elijan qué páginas tienen comentarios, añade un campo booleano al modelo de página y muéstralo en la pestaña `Settings` del editor de páginas. Este paso es opcional.

Añade el campo y el panel al modelo:

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # Keep your existing fields and panels.

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

Crea y aplica la migración. Reemplaza `blog` por el nombre de tu aplicación:

[inline-code-attrs-start title = 'Crear y aplicar la migración'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

En la plantilla de la página, comprueba el campo antes de incluir la plantilla de comentarios:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

Con `default=True`, las páginas existentes mostrarán comentarios después de la migración. Usa `default=False` para que los comentarios estén desactivados hasta que un editor los active.

Para cambiar la configuración, abre la página en el administrador de Wagtail, selecciona la pestaña `Settings`, cambia `Show comments` y publica la página. Desactivar la configuración oculta el widget y no elimina los comentarios de la página. Se mostrarán de nuevo cuando la configuración se vuelva a activar.

Añade el campo, el panel y la comprobación en la plantilla a cada tipo de página que necesite esta configuración.