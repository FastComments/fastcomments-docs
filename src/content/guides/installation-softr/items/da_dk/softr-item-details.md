Disse trin gælder for Softr Classic-apps.

En Item Details-blok viser hver post på samme side. Posten vælges via URL'en, for eksempel `https://yourapp.softr.app/item-details?recordId=XXXXX`. Én Custom Code-blok på den side betjener alle poster, og koden bruger postens ID til at identificere kommentartråden.

1. Åbn den side, der indeholder Item Details-blokken, i Softr Studio.
2. Tilføj en blok under Item Details-blokken, og vælg `Static`, derefter `Custom code`.
3. Åbn blokkens indstillinger og indsæt følgende kode:

[inline-code-attrs-start title = 'FastComments Softr Item Details-kode'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Softr SEO-URL'er slutter med /r/ efterfulgt af postens ID.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // Uden en post er der ingen tråd at vise.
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

Erstat `demo` med dit tenant-ID, som vises på [account code-siden](https://fastcomments.com/auth/my-account/get-acct-code).

Udgiv appen, og åbn derefter to poster fra din liste. Hver post har sin egen kommentartråd.

#### Post-URL'er

Softr dokumenterer to URL-former for en post: `recordId`-query-parameteren og SEO-formen `https://yourdomain.com/page-name/SEO-slug/r/recordID`. Koden læser postens ID fra begge former.

Hvis URL'en ikke indeholder et post-ID, renderer koden ikke widgetten.

#### Brug af flere Item Details-sider

Tråden identificeres ud fra postens ID og ikke ud fra siden. Hvis to Item Details-sider viser samme post, viser begge de samme kommentarer. For at holde trådene adskilt skal du ændre `softr-record-`-præfikset på en af siderne. Se [URL ID](/guide-customizations-and-configuration.html#url-id) for detaljer.