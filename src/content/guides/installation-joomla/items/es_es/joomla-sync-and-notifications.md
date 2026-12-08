La pestaña **Sync and Notifications** del plugin mantiene FastComments actualizado con tus artículos y notifica por correo electrónico a los autores sobre los comentarios nuevos. Ambas funciones necesitan el API Secret.

<div class="screenshot white-bg">
    <div class="title">Configuración de Sync and Notifications</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Configuración de Sync and Notifications" />
</div>

## Sincronización de páginas

Con **Sync Pages** activado (el valor predeterminado), al guardar un artículo se actualizan su título y URL en FastComments, de modo que el panel de moderación y los módulos Recent Discussions y Top Pages muestren el título actual. Al eliminar un artículo, vaciándolo de la papelera, se eliminan sus comentarios en FastComments. Un hilo que otro artículo todavía utiliza mediante un Thread Identifier no se elimina.

## Correos electrónicos a los autores

Con **Email Authors** activado, el plugin envía un correo electrónico al autor de un artículo cuando se aprueba un comentario nuevo en ese artículo. Utiliza la configuración de correo de Joomla. El plugin recibe los comentarios a través de un webhook de FastComments:

1. En tu cuenta de FastComments, ve a [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks).
2. Añade un webhook para comentarios nuevos y actualizados con esta URL, reemplazando `example.com` por la dirección de tu sitio:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

El plugin verifica la firma HMAC de cada solicitud con tu API Secret y rechaza las solicitudes sin firma con HTTP 403.

Cada comentario envía como máximo un correo electrónico. Un comentario en espera de moderación envía su correo electrónico cuando se aprueba, si eso ocurre dentro del día siguiente a su publicación. El spam y los comentarios del propio autor del artículo no envían ningún correo electrónico.