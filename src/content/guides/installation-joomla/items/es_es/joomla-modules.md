El paquete instala cuatro tipos de módulos. Joomla no los coloca en ninguna página hasta que tú lo hagas.

| Módulo | Descripción |
|---|---|
| **FastComments - Widget** | Comentarios, chat en vivo, chat colaborativo o chat de imágenes en cualquier página. |
| **FastComments - Recent Comments** | Los comentarios más recientes de todo tu sitio. |
| **FastComments - Recent Discussions** | Las páginas con la actividad de discusión más reciente. |
| **FastComments - Top Pages** | Tus páginas con más comentarios. |

## Añadir un módulo

1. Ve a `Content > Site Modules` y haz clic en `New`.
2. Elige uno de los módulos `FastComments - ...`.
3. Elige una posición de plantilla, como una barra lateral.
4. Usa **Menu Assignment** y **Access** para elegir en qué páginas se muestra y quién puede verlo.
5. Guarda.

Los módulos usan el Tenant ID, la región y la configuración SSO del plugin. Recent Comments, Recent Discussions y Top Pages pueden definir su propio Tenant ID, y Recent Comments y Recent Discussions permiten establecer el número de elementos a mostrar (de 1 a 50). La pestaña Advanced tiene las opciones Layout, Module Class y Caching de los módulos principales.

<div class="screenshot white-bg">
    <div class="title">Recent Comments en una barra lateral</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="Recent Comments en una barra lateral" />
</div>

## Módulo Widget

<div class="screenshot white-bg">
    <div class="title">Módulo Widget configurado como chat en vivo para todo el sitio</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Módulo Widget configurado como chat en vivo para todo el sitio" />
</div>

| Configuración | Descripción |
|---|---|
| **Widget** | Comentarios, Chat en Vivo, Chat Colaborativo, Chat Colaborativo + Comentarios, o Chat de Imágenes. |
| **Thread Identifier** | Vacío da a cada página su propio hilo: una página de artículo usa el hilo del artículo, otras páginas usan su URL. Un valor hace que todas las páginas donde se muestra el módulo compartan ese hilo, como `site-chat` para un chat en vivo para todo el sitio. |
| **Content Selector** | Para Chat Colaborativo y Chat de Imágenes, un selector CSS del elemento al que se adjuntará. |

El módulo Widget coloca FastComments en páginas que el plugin no cubre, como páginas de contacto, páginas de categorías y componentes de terceros. En una página de artículo puede añadir un widget diferente al hilo del artículo, como un chat en vivo junto a los comentarios del plugin. No repite un widget que la página ya muestra para el mismo hilo, por lo que un módulo de Comentarios en un artículo donde el plugin ya muestra comentarios no renderiza nada.