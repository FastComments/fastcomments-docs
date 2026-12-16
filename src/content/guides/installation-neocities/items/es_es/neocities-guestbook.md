Un libro de visitas (guestbook) es una página con un único hilo de comentarios que los visitantes firman. En Neocities es un archivo HTML separado que contiene el widget de FastComments.

1. En el [Dashboard](https://neocities.org/dashboard) de Neocities, haz clic en `New File`.
2. Escribe `guestbook.html` y haz clic en `Create`.
3. Pasa el cursor sobre `guestbook.html` y haz clic en `Edit`.
4. Reemplaza el contenido del archivo con la siguiente página.
5. Haz clic en `Save`.

[inline-code-attrs-start title = 'Página de libro de visitas de Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Guestbook</title>
</head>
<body>
    <h1>Guestbook</h1>
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: 'guestbook',
            defaultSortDirection: 'NF',
            showLiveRightAway: true
        });
    </script>
</body>
</html>
[inline-code-end]

La página se publica en `/guestbook` en el sitio. Enlázala desde las otras páginas, por ejemplo con `<a href="/guestbook">Guestbook</a>`.

El código establece tres opciones:

- `urlId: 'guestbook'` le da al hilo un identificador fijo. Las entradas permanecen asociadas al libro de visitas aunque el archivo sea renombrado o movido.
- `defaultSortDirection: 'NF'` muestra primero las entradas más recientes.
- `showLiveRightAway: true` añade las nuevas entradas a la página a medida que los visitantes firman. Sin esta opción, las nuevas entradas se mantienen detrás de un botón como "Show 2 New Comments". Consulta [Show Live Comments Right Away](/guide-customizations-and-configuration.html#show-live-right-away).

Para añadir el libro de visitas a una página existente, pega solo el `<div>` y las dos etiquetas `<script>` en esa página.

Las entradas se gestionan desde la página [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) del panel de FastComments. Para mantener las nuevas entradas en espera hasta que sean aprobadas, consulta [How Approvals Work](/guide-moderation.html#moderation-approvals).

La página [Modern Guestbook](https://fastcomments.com/modern-guestbook) describe lo que ofrece un libro de visitas de FastComments y muestra el mismo código para otras plataformas de sitios web.