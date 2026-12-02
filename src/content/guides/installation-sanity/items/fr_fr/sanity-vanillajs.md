Les frontends qui n'utilisent pas React, comme Astro, Nuxt ou les templates rendus côté serveur, peuvent charger le widget avec le script FastComments. Le template qui affiche l'article écrit le `_id` du document dans un attribut `data-document-id`, et le script le transmet au widget comme `urlId` :

[inline-code-attrs-start title = 'Code FastComments pour Sanity'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Si vous êtes connecté à FastComments, l'extrait ci-dessus contient votre ID de tenant. Sinon, remplacez `demo` par votre ID de tenant.

Remplacez `SANITY_DOCUMENT_ID` par l'expression du template correspondant au `_id` publié du document. Par exemple, dans un composant Astro, l'attribut s'écrit `data-document-id={post._id}`, et dans un template Vue `:data-document-id="post._id"`.

Si votre compte FastComments se trouve dans la région UE, chargez le script depuis `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` et ajoutez `region: 'eu'` à l'objet passé à `window.FastCommentsUI`.

FastComments fournit également des bibliothèques de composants pour d'autres frameworks, notamment [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) et [Svelte](/guide-lib-svelte.html). Avec ces bibliothèques, passez le `_id` comme option `urlId` du widget de commentaires.