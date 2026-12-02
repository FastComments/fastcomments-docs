Kopieer de volgende code naar `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Hexo FastComments Script'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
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

Als je bent ingelogd bij FastComments, bevat het bovenstaande fragment je tenant ID. Vervang anders `demo` door je tenant ID.

Het script werkt als volgt:

- `hexo.extend.injector.register` voegt de HTML in vóór de afsluitende `</body>`-tag van elke gegenereerde pagina.
- Het derde argument, `post`, beperkt de injectie tot berichtpagina's, dit zijn de pagina's waar Hexo's `is_post()`-helper `true` is. Home-, archief-, categorie-, tag- en losse pagina's ontvangen de widget niet. Een bericht dat een andere `layout` in zijn front-matter instelt, wordt gematcht op die layoutnaam in plaats van op `post`.
- De widgetcontainer wordt geplaatst na het eerste `<article>`-element op de pagina. Als het thema geen `<article>`-element gebruikt, wordt de container toegevoegd aan het einde van de paginabody.
- `urlId` wordt ingesteld op het pad van het bericht, bijvoorbeeld `/2026/01/15/hello-world/`. De commentaardraad van een bericht wordt geïdentificeerd aan de hand van dit pad, dus dezelfde draad wordt geladen op de lokale previews-server en op de uitgerolde site. Als je later de instelling `permalink` of `root` in `_config.yml` wijzigt, veranderen de paden en worden bestaande draden niet langer gematcht aan hun berichten.

Geïnjecteerde waarden worden eenmalig gegenereerd wanneer Hexo start, daarom leest de code het paginapad in de browser met `window.location.pathname` in plaats van templatevariabelen zoals `page.path` te gebruiken.