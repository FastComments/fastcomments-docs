El JavaScript personalizado se aplica a todo el proyecto, incluidos todos los workspaces e idiomas. Para mostrar comentarios solo en algunos artículos, reemplace la función `shouldShowComments` en el código del [Paso 2](#document360-add-javascript). La función recibe la ruta del artículo y devuelve `true` para mostrar los comentarios o `false` para ocultarlos.

El slug de un artículo es el último segmento de su URL. Por ejemplo, el slug de `docs.example.com/docs/set-up-billing` es `set-up-billing`.

#### Excluir artículos

[inline-code-attrs-start title = 'Ocultar comentarios en artículos seleccionados'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Incluir solo artículos seleccionados

[inline-code-attrs-start title = 'Mostrar comentarios solo en artículos seleccionados'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Limitar los comentarios a un workspace

En un proyecto con más de un workspace, la URL del artículo puede contener el slug del workspace, como en `docs.example.com/v1/docs/set-up-billing`. Reemplace `/v1/` por el segmento de ruta de su workspace:

[inline-code-attrs-start title = 'Mostrar comentarios en un solo workspace'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

Las `Code inclusion/exclusion conditions` en `Connections` > `Integrations` se aplican a las integraciones. No se aplican al código de la pestaña `JavaScript`.