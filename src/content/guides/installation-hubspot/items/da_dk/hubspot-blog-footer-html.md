Fanen `Templates` i blogindstillingerne har sektionerne `Header HTML` og `Footer HTML`. HubSpot udsender Footer HTML via HubL-variablen `standard_footer_includes`, som side- og blogskabeloner skal placere før det afsluttende `</body>`-tag. Kode, der tilføjes der, køres på hvert indlæg uden at redigere blogindlæggets skabelon.

1. I din HubSpot-konto skal du klikke på indstillingsikonet i den øverste navigationsbjælke.
2. I venstre sidebjælke skal du gå til `Content` > `Blog`.
3. Hvis kontoen har mere end én blog, skal du vælge bloggen i rullemenuen `Current view`.
4. Klik på fanen `Templates`.
5. Vælg `Use custom header/footer HTML for blog posts`. Uden denne indstilling gælder Footer HTML også for bloglistesiden, som derefter ville vise sin egen kommentartråd.
6. Indsæt kodestykket nedenfor i footer HTML til blogindlæg.
7. Klik på `Save` i nederste venstre hjørne.

[inline-code-attrs-start title = 'HubSpot Blog Footer HTML Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // The widget is inserted after the first element matching this selector.
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

Erstat `demo` med dit tenant-ID, som vises i [kodestykket i din FastComments-konto](https://fastcomments.com/auth/my-account/get-acct-code).

Scriptet placerer widgetten efter det første `<article>`-element på siden. Hvis din blogindlægsskabelon ikke omslutter indlægget i et `<article>`-element, skal du sætte `afterSelector` til en CSS-selektor, der matcher det element, kommentarerne skal følge efter, f.eks. containeren for indlæggets brødtekst. Hvis intet element matcher, tilføjes widgetten til slutningen af `<main>`-elementet, eller til slutningen af siden, hvis der ikke er noget `<main>`-element.

Hvis der allerede findes et element med ID'et `fastcomments-widget` på siden, renderer scriptet widgetten i det element i stedet.

`urlId` sættes til sidestien, så hvert indlæg har sin egen kommentartråd, og query-parametre eller et andet domæne opretter ikke en separat tråd. Ændring af et indlægs URL-slug ændrer dets sti, hvilket starter en ny, tom tråd for det indlæg. Metoden med [kodet blogindlægsskabelon](#hubspot-blog-post-template) identificerer i stedet tråde via indlægs-ID.