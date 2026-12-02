Frontendi, ki ne uporabljajo Reacta, kot so Astro, Nuxt ali strežniško renderirane predloge, lahko widget naložijo s skripto FastComments. Predloga, ki upodablja vnos, zapiše `documentId` vnosa v atribut `data-entry-id`, skripta pa ga podala widgetu kot `urlId`:

[inline-code-attrs-start title = 'Strapi FastComments koda'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-entry-id="ENTRY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

Če ste prijavljeni v FastComments, zgornji izsek vsebuje vaš ID najemnika. Sicer zamenjajte `demo` s svojim ID-jem najemnika.

Zamenjajte `ENTRY_DOCUMENT_ID` s predlognim izrazom za `documentId` vnosa. Na primer, v komponenti Astro se atribut zapiše kot `data-entry-id={article.documentId}`, v predlogi Vue pa kot `:data-entry-id="article.documentId"`.

Če je vaš račun FastComments v regiji EU, naložite skripto iz `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` in dodajte `region: 'eu'` v objekt, podan funkciji `window.FastCommentsUI`.

FastComments ponuja tudi knjižnice komponent za druge ogrodja, vključno z [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) in [Svelte](/guide-lib-svelte.html). S temi knjižnicami podajte `documentId` kot možnost `urlId` widgeta za komentarje.