Indsæt følgende kode i filen på det sted, hvor kommentarsektionen skal være, for eksempel direkte før det afsluttende `</body>`-tag:

[inline-code-attrs-start title = 'Neocities FastComments Kode'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

Når du er logget ind på FastComments, indeholder kodestykket dit tenant-ID i stedet for `demo`. Hvis der stadig står `tenantId: 'demo'`, skal du logge ind og genindlæse denne side, eller erstatte `demo` med dit tenant-ID.

`<div>`-elementet er containeren, som widget'en renderes i. For at placere kommentarsektionen et andet sted på siden, skal du flytte `<div>`-elementet og beholde de to `<script>`-tags efter det.