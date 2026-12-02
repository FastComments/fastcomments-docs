Frontendi, ki ne uporabljajo Reacta, kot so Astro, Nuxt ali strežniško renderirane predloge, lahko widget naložijo s skripto FastComments. Predloga, ki izrisuje objavo, zapiše `_id` dokumenta v atribut `data-document-id`, skripta pa ga widgetu posreduje kot `urlId`:

[inline-code-attrs-start title = 'Koda Sanity FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-document-id="SANITY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-document-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

Če ste prijavljeni v FastComments, zgornji izsek vsebuje vaš ID najemnika. V nasprotnem primeru zamenjajte `demo` z vašim ID-jem najemnika.

`SANITY_DOCUMENT_ID` zamenjajte z izrazom predloge za objavljeni `_id` dokumenta. Na primer, v komponenti Astro se atribut zapiše kot `data-document-id={post._id}`, v predlogi Vue pa kot `:data-document-id="post._id"`.

Če je vaš račun FastComments v regiji EU, naložite skripto iz `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` in v objekt, posredovan funkciji `window.FastCommentsUI`, dodajte `region: 'eu'`.

FastComments ponuja tudi knjižnice komponent za druge ogrodja, med drugim za [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) in [Svelte](/guide-lib-svelte.html). S temi knjižnicami podajte `_id` kot možnost `urlId` widgeta za komentarje.