Deze stappen gelden voor Softr Classic apps.

Een Item Details block toont elke record op dezelfde pagina. De record wordt geselecteerd via de URL, bijvoorbeeld `https://yourapp.softr.app/item-details?recordId=XXXXX`. Eén Custom Code block op die pagina bedient alle records, en de code gebruikt de record ID om de comment thread te identificeren.

1. Open de pagina die het Item Details block bevat in Softr Studio.
2. Voeg een block toe onder het Item Details block, en selecteer `Static`, vervolgens `Custom code`.
3. Open de block instellingen en plak de volgende code:

[inline-code-attrs-start title = 'FastComments Softr Item Details Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Softr SEO URLs eindigen op /r/ gevolgd door de record ID.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // Zonder een record is er geen thread om te tonen.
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

Vervang `demo` door je tenant ID, die wordt getoond op de [account code pagina](https://fastcomments.com/auth/my-account/get-acct-code).

Publiceer de app en open vervolgens twee records uit je lijst. Elke record heeft zijn eigen comment thread.

#### Record URLs

Softr documenteert twee URL-vormen voor een record: de `recordId` query parameter, en de SEO-vorm `https://yourdomain.com/page-name/SEO-slug/r/recordID`. De code leest de record ID uit beide vormen.

Als de URL geen record ID bevat, rendert de code de widget niet.

#### Gebruik van Meerdere Item Details Pagina's

De thread wordt geïdentificeerd door de record ID en niet door de pagina. Als twee Item Details pagina's dezelfde record tonen, tonen beide dezelfde comments. Om de threads gescheiden te houden, wijzig het `softr-record-` voorvoegsel op een van de pagina's. Zie [URL ID](/guide-customizations-and-configuration.html#url-id) voor details.