Crea una plantilla que contenga solo el código del widget, de modo que varios tipos de página puedan usarla. En un proyecto creado con `wagtail start mysite`, las plantillas de todo el proyecto están en `mysite/templates/`. Crea `mysite/templates/includes/fastcomments.html` con el siguiente contenido:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

Reemplaza `demo` con tu ID de tenant, que se muestra en el [fragmento de código de tu cuenta de FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Si tu cuenta de FastComments está en la región de la UE, carga el script desde `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` y añade `region: 'eu'` al objeto de configuración.

#### Valores en la Plantilla

- `page.pk` es el ID de la página. Se usa como [urlId](/guide-customizations-and-configuration.html#url-id), que identifica el hilo de comentarios. El hilo permanece vinculado a la página cuando cambia su slug.
- `fullpageurl` genera la URL absoluta de la página. FastComments la usa en los correos de notificación y en los enlaces de moderación.
- `page.title` se almacena junto con el hilo para su uso en las herramientas de moderación.

El filtro `stringformat:"s"` genera el ID sin formato numérico. Con la configuración `USE_THOUSAND_SEPARATOR` de Django habilitada, `{{ page.pk }}` puede renderizarse como `1,234`, lo que cambiaría la identidad del hilo. El filtro `escapejs` escapa comillas y otros caracteres para que un título o una URL no puedan romper la cadena de JavaScript.

#### Nombre de Host del Sitio

Wagtail construye la URL absoluta a partir del `Hostname` y el `Port` del registro del sitio, que se edita en el administrador de Wagtail en `Settings` → `Sites`. Un nuevo proyecto de Wagtail tiene un registro de sitio con el nombre de host `localhost`. Establece el nombre de host en tu dominio y el puerto en `443` si el sitio usa HTTPS. Con cualquier otro puerto, Wagtail genera URLs que comienzan con `http://`.

Wagtail no devuelve ninguna URL para una página que no pertenece a ningún registro de sitio. La plantilla omite `url` en ese caso.

#### Vistas Previas

Wagtail establece `request.is_preview` en true cuando un editor previsualiza una página, y la plantilla no genera el widget en las vistas previas. Una página nueva que aún no se ha guardado no tiene ID, por lo que su vista previa no tiene ningún hilo que cargar. Usa la página publicada para comprobar el widget.