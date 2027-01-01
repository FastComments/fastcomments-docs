Ces étapes s'appliquent aux applications Softr Classic.

Un bloc Item Details affiche chaque enregistrement sur la même page. L'enregistrement est sélectionné par l'URL, par exemple `https://yourapp.softr.app/item-details?recordId=XXXXX`. Un seul bloc Custom Code sur cette page sert tous les enregistrements, et le code utilise l'ID de l'enregistrement pour identifier le fil de commentaires.

1. Ouvrez la page qui contient le bloc Item Details dans Softr Studio.
2. Ajoutez un bloc sous le bloc Item Details, et sélectionnez `Static`, puis `Custom code`.
3. Ouvrez les paramètres du bloc et collez le code suivant :

[inline-code-attrs-start title = 'Code FastComments pour Item Details de Softr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Les URL SEO de Softr se terminent par /r/ suivi de l'ID de l'enregistrement.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // Sans enregistrement, il n'y a pas de fil à afficher.
        if (!recordId) {
            return;
        }

        window.fcConfigs = [{
            tenantId: 'demo',
            urlId: 'softr-record-' + recordId,
            url: window.location.href,
            pageTitle: document.title
        }];
    })();
</script>
[inline-code-end]

Remplacez `demo` par votre ID de tenant, qui est affiché sur la [page du code de compte](https://fastcomments.com/auth/my-account/get-acct-code).

Publiez l'application, puis ouvrez deux enregistrements depuis votre liste. Chaque enregistrement a son propre fil de commentaires.

#### URL des enregistrements

Softr documente deux formes d'URL pour un enregistrement : le paramètre de requête `recordId`, et la forme SEO `https://yourdomain.com/page-name/SEO-slug/r/recordID`. Le code lit l'ID de l'enregistrement depuis l'une ou l'autre forme.

Si l'URL ne contient aucun ID d'enregistrement, le code ne rend pas le widget.

#### Utilisation de plusieurs pages Item Details

Le fil est identifié par l'ID de l'enregistrement et non par la page. Si deux pages Item Details affichent le même enregistrement, les deux montrent les mêmes commentaires. Pour garder les fils séparés, modifiez le préfixe `softr-record-` sur l'une des pages. Voir [URL ID](/guide-customizations-and-configuration.html#url-id) pour plus de détails.