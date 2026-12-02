Frontendovi koji ne koriste React, poput Astro, Nuxt ili server-renderiranih predložaka, mogu učitati widget FastComments skriptom. Predložak koji renderira post zapisuje `_id` dokumenta u atribut `data-document-id`, a skripta ga prosljeđuje widgetu kao `urlId`:

[inline-code-attrs-start title = 'Sanity FastComments kod'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Ako ste prijavljeni u FastComments, gornji isječak sadrži vaš tenant ID. U suprotnom, zamijenite `demo` svojim tenant ID-om.

Zamijenite `SANITY_DOCUMENT_ID` izrazom predloška za objavljeni `_id` dokumenta. Na primjer, u Astro komponenti atribut se zapisuje kao `data-document-id={post._id}`, a u Vue predlošku kao `:data-document-id="post._id"`.

Ako je vaš FastComments račun u EU regiji, učitajte skriptu s `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodajte `region: 'eu'` u objekt koji se prosljeđuje funkciji `window.FastCommentsUI`.

FastComments također nudi biblioteke komponenti za druge frameworkove, uključujući [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) i [Svelte](/guide-lib-svelte.html). S ovim bibliotekama proslijedite `_id` kao opciju `urlId` widgeta za komentare.