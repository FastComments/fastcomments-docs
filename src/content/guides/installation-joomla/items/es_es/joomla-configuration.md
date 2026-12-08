La configuración del plugin se encuentra en `System > Manage > Plugins > Content - FastComments`. Los módulos usan el Tenant ID, la región y la configuración SSO del plugin, por lo que este es el único lugar donde deben introducirse.

<div class="screenshot white-bg">
    <div class="title">Configuración del plugin</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="Configuración del plugin" />
</div>

## Pestaña Plugin

| Configuración | Descripción |
|---|---|
| **Tenant ID** | Tu Tenant ID de FastComments, disponible en [Settings > API/SSO](https://fastcomments.com/auth/my-account/api). Obligatorio. |
| **API Secret** | De la misma página. Necesario para SSO seguro, sincronización de páginas y correos de autores. |
| **Data Region** | **United States** para cuentas en fastcomments.com, **European Union** para cuentas en eu.fastcomments.com. **Custom** muestra los campos CDN URL y Site URL para un despliegue dedicado. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments, o Image Chat. Ver Estilos de comentarios. |
| **Comment Counts in Listings** | Muestra el número de comentarios de cada artículo en las vistas de categoría, blog, destacados y archivo. |

## Pestaña Where to Show

| Configuración | Descripción |
|---|---|
| **Who Sees Comments** | El nivel de acceso de visualización que necesita un visitante para ver los comentarios y los recuentos. Por defecto es Public. |
| **Categories** | Todas las categorías, solo las categorías seleccionadas, o todas excepto las seleccionadas. Las subcategorías no se incluyen automáticamente. |

Usa **Who Sees Comments** para restringir los comentarios a un grupo de usuarios. La propia configuración **Access** del plugin, en la columna de la derecha, debe permanecer en Public, porque los webhooks de FastComments llegan al sitio como invitados.

Cada artículo puede anular estas reglas desde su pestaña FastComments en el editor de artículos. Ver Configuración por artículo.

## Identificadores de hilo

El hilo de comentarios de cada artículo se identifica mediante `joomla-article-<id>`, usando el ID numérico del artículo, por lo que el hilo permanece igual cuando cambian el título, el alias o la categoría del artículo. La URL de la página enviada con el hilo es la URL canónica del artículo, sin parámetros de seguimiento como `utm_source`.

<sup>¡Nota!</sup> El widget de comentarios solo se muestra en la vista de artículo individual. Las vistas de categoría, blog, destacados y archivo muestran un recuento de comentarios cuando **Comment Counts in Listings** está activado.