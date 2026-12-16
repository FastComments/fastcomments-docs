Dezelfde code kan ongewijzigd in elke pagina worden geplakt die reacties nodig heeft. Elke pagina krijgt zijn eigen reactiedraad, geïdentificeerd aan de hand van het adres van de pagina.

Neocities serveert een HTML-bestand zonder de `.html`-extensie en leidt `/about.html` om naar `/about`. Een pagina heeft daarom één adres en één draad.

Neocities heeft geen paginasjablonen, dus de code wordt aan elk HTML-bestand afzonderlijk toegevoegd. Een site die is gebouwd met een static site generator en naar Neocities is geüpload, kan de code één keer plaatsen in het layoutbestand van de generator.

## Een Draad Behouden Bij Het Hernoemen van een Bestand

Het hernoemen of verplaatsen van een bestand verandert het adres van de pagina. De pagina toont dan een nieuwe, lege draad, en de bestaande reacties blijven gekoppeld aan het oude adres.

Om de reacties aan een pagina gekoppeld te houden, ongeacht de bestandsnaam, stel je een vaste `urlId` in:

[inline-code-attrs-start title = 'Neocities FastComments Code Met een Vaste urlId'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

Gebruik op elke pagina een andere `urlId`. Pagina's die dezelfde `urlId` gebruiken, tonen dezelfde draad. Zie [Hoe Reacties Gekoppeld Zijn aan Pagina's en Artikelen](/guide-customizations-and-configuration.html#url-id) voor details.