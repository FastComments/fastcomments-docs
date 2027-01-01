Con Secure SSO, los visitantes que han iniciado sesión en tu sitio Django comentan con su cuenta del sitio. El [paquete Django de FastComments](/guide-lib-django.html) crea los datos SSO firmados en el servidor y muestra el widget con una template tag.

El paquete es compatible con Django 4.2, 5.0, 5.1 y 5.2, y requiere Python 3.10 o posterior. Wagtail 8.1 es compatible con Django 5.2, 6.0 y 6.1, por lo que con Wagtail 8.1 el paquete aplica a proyectos que usan Django 5.2. En otras versiones de Django, genera los datos SSO en tu propio código de servidor como se describe en la [documentación de Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

#### Usar el paquete en la plantilla de comentarios

Instala el paquete y añade `fastcomments_django` a `INSTALLED_APPS` como se describe en la [documentación del paquete](/guide-lib-django.html). Luego añade la configuración a tu archivo de settings:

[inline-code-attrs-start title = 'Configuración de FastComments'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import os

FASTCOMMENTS = {
    "TENANT_ID": os.environ["FASTCOMMENTS_TENANT_ID"],
    "API_KEY": os.environ["FASTCOMMENTS_API_KEY"],
    "SSO": {
        "ENABLED": True,
        "MODE": "secure",
    },
}
[inline-code-end]

`API_KEY` es tu [secreto de API de FastComments](https://fastcomments.com/auth/my-account/api-secret). No lo incluyas en una plantilla ni en JavaScript.

Reemplaza el contenido de `includes/fastcomments.html` con la template tag:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

Los enlaces de inicio y cierre de sesión del widget usan los patrones de URL de Django llamados `login` y `logout`. Si tu proyecto usa otras URLs, configura `LOGIN_URL` y `LOGOUT_URL` en los ajustes de `SSO`.

La tag lee el usuario que ha iniciado sesión desde la request. Las cuentas de administración de Wagtail son usuarios de Django, por lo que un editor que ha iniciado sesión en el admin también comenta con esa cuenta en el sitio público.

Por defecto, el paquete usa la clave primaria del usuario de Django como ID de usuario de FastComments. La documentación del paquete describe cómo mapear el ID, el nombre y el avatar a otros campos. Elige el ID antes del lanzamiento, porque cambiarlo más adelante separa a los usuarios de sus comentarios existentes.

La salida de esta plantilla contiene datos del usuario que ha iniciado sesión. No la coloques dentro de un fragmento de plantilla cacheado ni la sirvas desde una caché de página compartida entre usuarios.