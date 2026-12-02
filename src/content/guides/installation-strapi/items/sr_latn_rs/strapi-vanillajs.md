Frontendovi koji ne koriste React, kao što su Astro, Nuxt ili server-renderisani šabloni, mogu učitati vidžet pomoću FastComments skripte. Šablon koji renderuje unos upisuje `documentId` unosa u atribut `data-entry-id`, a skripta ga prosleđuje vidžetu kao `urlId`:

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

Ako ste prijavljeni na FastComments, gornji isečak sadrži vaš tenant ID. U suprotnom, zamenite `demo` svojim tenant ID-om.

Zamenite `ENTRY_DOCUMENT_ID` izrazom šablona za `documentId` unosa. Na primer, u Astro komponenti atribut se piše kao `data-entry-id={article.documentId}`, a u Vue šablonu kao `:data-entry-id="article.documentId"`.

Ako je vaš FastComments nalog u EU regionu, učitajte skriptu sa `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodajte `region: 'eu'` u objekat koji se prosleđuje funkciji `window.FastCommentsUI`.

FastComments takođe pruža biblioteke komponenti za druge frameworke, uključujući [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) i [Svelte](/guide-lib-svelte.html). Sa ovim bibliotekama, prosledite `documentId` kao opciju `urlId` vidžeta za komentare.