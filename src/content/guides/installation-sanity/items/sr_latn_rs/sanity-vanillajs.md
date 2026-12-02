Frontendovi koji ne koriste React, poput Astro, Nuxt ili server-renderisanih šablona, mogu učitati vidžet pomoću FastComments skripte. Šablon koji renderuje post upisuje `_id` dokumenta u atribut `data-document-id`, a skripta ga prosleđuje vidžetu kao `urlId`:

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

Ako ste prijavljeni na FastComments, gornji isečak sadrži vaš tenant ID. U suprotnom, zamenite `demo` svojim tenant ID-om.

Zamenite `SANITY_DOCUMENT_ID` šablon izrazom za objavljeni `_id` dokumenta. Na primer, u Astro komponenti atribut se piše kao `data-document-id={post._id}`, a u Vue šablonu kao `:data-document-id="post._id"`.

Ako je vaš FastComments nalog u EU regionu, učitajte skriptu sa `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodajte `region: 'eu'` u objekat koji se prosleđuje `window.FastCommentsUI`.

FastComments takođe pruža biblioteke komponenti za druge frameworke, uključujući [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) i [Svelte](/guide-lib-svelte.html). Sa ovim bibliotekama, prosledite `_id` kao opciju `urlId` vidžeta za komentare.