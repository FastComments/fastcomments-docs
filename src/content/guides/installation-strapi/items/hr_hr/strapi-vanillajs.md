Frontendovi koji ne koriste React, poput Astro, Nuxt ili server-renderiranih predložaka, mogu učitati widget FastComments skriptom. Predložak koji renderira unos zapisuje `documentId` unosa u atribut `data-entry-id`, a skripta ga prosljeđuje widgetu kao `urlId`:

[inline-code-attrs-start title = 'Strapi FastComments kod'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Ako ste prijavljeni u FastComments, gornji isječak sadrži vaš tenant ID. U suprotnom, zamijenite `demo` svojim tenant ID-om.

Zamijenite `ENTRY_DOCUMENT_ID` izrazom predloška za `documentId` unosa. Na primjer, u Astro komponenti atribut se zapisuje kao `data-entry-id={article.documentId}`, a u Vue predlošku kao `:data-entry-id="article.documentId"`.

Ako je vaš FastComments račun u EU regiji, učitajte skriptu s `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodajte `region: 'eu'` u objekt koji se prosljeđuje `window.FastCommentsUI`.

FastComments također nudi biblioteke komponenti za druge frameworkove, uključujući [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) i [Svelte](/guide-lib-svelte.html). S ovim bibliotekama proslijedite `documentId` kao opciju `urlId` widgeta za komentare.