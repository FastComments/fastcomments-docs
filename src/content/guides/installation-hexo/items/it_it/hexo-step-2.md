Copia il seguente codice in `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Script Hexo FastComments'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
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

Se hai effettuato l'accesso a FastComments, lo snippet sopra contiene il tuo tenant ID. In caso contrario, sostituisci `demo` con il tuo tenant ID.

Lo script si comporta come segue:

- `hexo.extend.injector.register` inserisce l'HTML prima del tag di chiusura `</body>` di ogni pagina generata.
- Il terzo argomento, `post`, limita l'iniezione alle pagine dei post, ovvero le pagine in cui l'helper `is_post()` di Hexo è `true`. Le pagine home, archivio, categoria, tag e standalone non ricevono il widget. Un post che imposta un `layout` diverso nel suo front-matter viene associato a quel nome di layout invece che a `post`.
- Il contenitore del widget viene posizionato dopo il primo elemento `<article>` della pagina. Se il tema non utilizza un elemento `<article>`, il contenitore viene aggiunto alla fine del corpo della pagina.
- `urlId` è impostato sul percorso del post, ad esempio `/2026/01/15/hello-world/`. Il thread di commenti di un post è identificato da questo percorso, quindi lo stesso thread viene caricato sia sul server di anteprima locale che sul sito pubblicato. Se in seguito modifichi le impostazioni `permalink` o `root` in `_config.yml`, i percorsi cambiano e i thread esistenti non vengono più associati ai loro post.

I valori iniettati vengono generati una sola volta all'avvio di Hexo, quindi il codice legge il percorso della pagina nel browser con `window.location.pathname` invece di utilizzare variabili di template come `page.path`.