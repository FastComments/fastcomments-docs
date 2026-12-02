I temaets HTML skal du finde det afsluttende `{/block:Posts}`-tag. Tumblr renderer alt mellem `{block:Posts}` og `{/block:Posts}` én gang for hvert indlæg. Indsæt følgende kode direkte før `{/block:Posts}`:

[inline-code-attrs-start title = 'Tumblr FastComments-kode'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

Når du er logget ind på FastComments, indeholder kodestykket dit tenant-ID i stedet for `demo`. Hvis der stadig står `tenantId: 'demo'`, skal du logge ind og genindlæse denne side eller erstatte `demo` med dit tenant-ID.

For at kontrollere resultatet skal du klikke på `Update Preview`. Når du er færdig, skal du klikke på tilbage-pilen og derefter klikke på `Save`.

Koden fungerer således:

- `{block:PermalinkPage}` renderer sit indhold kun på indlæggets permalink-sider, så widgetten ikke tilføjes til sider, der viser flere indlæg.
- `{PostID}` er indlæggets numeriske ID og bruges som `urlId`. Kommentartråden forbliver knyttet til indlægget, hvis dets permalink ændres.
- `{JSPermalink}` udsender indlæggets permalink som en JavaScript-streng, inklusive anførselstegnene. Den gemmes som linket til indlægget i notifikationer og moderationsværktøjer.

For at placere widgetten et andet sted på permalink-siden skal du flytte koden til en anden placering inden for `{block:Posts}`-blokken.