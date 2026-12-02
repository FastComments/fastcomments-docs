Copia el siguiente código en `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Script de FastComments para Hexo'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo.extend.injector.register('body_end', `
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.createElement('div');
        container.id = 'fastcomments-widget';
        var article = document.querySelector('article');
        if (article) {
            article.insertAdjacentElement('afterend', container);
        } else {
            document.body.appendChild(container);
        }
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
`, 'post');
[inline-code-end]

Si has iniciado sesión en FastComments, el fragmento anterior contiene tu ID de inquilino. De lo contrario, reemplaza `demo` con tu ID de inquilino.

El script se comporta de la siguiente manera:

- `hexo.extend.injector.register` inserta el HTML antes de la etiqueta de cierre `</body>` de cada página generada.
- El tercer argumento, `post`, limita la inyección a las páginas de publicaciones, que son las páginas donde el helper `is_post()` de Hexo es `true`. Las páginas de inicio, archivo, categoría, etiqueta y páginas independientes no reciben el widget. Una publicación que define un `layout` diferente en su front-matter se identifica por el nombre de ese layout en lugar de `post`.
- El contenedor del widget se coloca después del primer elemento `<article>` de la página. Si el tema no utiliza un elemento `<article>`, el contenedor se añade al final del cuerpo de la página.
- `urlId` se establece con la ruta de la publicación, por ejemplo `/2026/01/15/hello-world/`. El hilo de comentarios de una publicación se identifica por esta ruta, por lo que el mismo hilo se carga tanto en el servidor de vista previa local como en el sitio desplegado. Si más adelante cambias la configuración de `permalink` o `root` en `_config.yml`, las rutas cambian y los hilos existentes dejan de coincidir con sus publicaciones.

Los valores inyectados se generan una sola vez cuando Hexo se inicia, por lo que el código lee la ruta de la página en el navegador con `window.location.pathname` en lugar de usar variables de plantilla como `page.path`.