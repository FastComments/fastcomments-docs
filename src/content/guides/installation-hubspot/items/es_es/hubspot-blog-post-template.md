Una plantilla de entrada de blog codificada (un archivo de plantilla anotado con `templateType: blog_post`) puede renderizar el widget con HubL. Este método establece `urlId` en el ID de la entrada, que permanece igual cuando cambia el slug de la URL de la entrada.

Crear y editar plantillas en el design manager requiere el permiso Design tools en HubSpot.

1. En tu cuenta de HubSpot, ve a `Content` > `Design Manager`. Si tu cuenta muestra un menú `More`, ve a `More` > `Content` > `Design Manager`.
2. En el finder, haz clic en la plantilla de entrada de blog que usa tu blog. La plantilla se muestra en el editor de código.
3. Encuentra el bloque que genera el módulo de comentarios de HubSpot. En el tema boilerplate de HubSpot se ve así:

[inline-code-attrs-start title = 'Módulo de comentarios de HubSpot en una plantilla de entrada de blog'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. Reemplaza ese bloque con el fragmento de abajo. Si la plantilla no tiene bloque de comentarios, añade el fragmento después del elemento que genera `content.post_body`.

[inline-code-attrs-start title = 'Fragmento de plantilla de entrada de blog de HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. Usa el menú desplegable `Preview` para revisar la plantilla y luego haz clic en `Publish changes`.

Reemplaza `demo` con tu ID de tenant, que se muestra en el [fragmento de código de tu cuenta de FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

El fragmento usa estas variables de HubL:

- `content.id`: el ID único de la entrada de blog. Se usa como [urlId](/guide-customizations-and-configuration.html#url-id), de modo que cada entrada tiene su propio hilo.
- `content.absolute_url`: la URL completa de la entrada. FastComments la usa para enlazar a la entrada desde los correos de notificación y la página de moderación.
- `content.name`: el título de la entrada, que se guarda con el hilo para usarlo en las herramientas de moderación.

El filtro `escape_js` escapa los valores para que las comillas en un título o URL no rompan la cadena de JavaScript.

Si la plantilla de entrada de blog pertenece a un tema que no se puede editar directamente, como un tema instalado desde el marketplace de HubSpot, la [documentación de temas secundarios](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes) de HubSpot describe cómo crear un tema secundario y sobrescribir las plantillas del tema principal. La cantidad de temas secundarios que puede tener una cuenta depende de su suscripción de HubSpot.