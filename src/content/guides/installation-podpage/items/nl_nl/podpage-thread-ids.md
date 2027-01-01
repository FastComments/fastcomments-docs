Elke pagina heeft zijn eigen commentaardraad. Standaard identificeert de widget de draad via de pagina-URL, zodat dezelfde code op meer dan één aangepaste pagina kan worden geplakt.

Het wijzigen van de slug van de pagina, of het koppelen van een aangepast domein aan de site, wijzigt de pagina-URL. De pagina toont dan een nieuwe, lege draad. Om dezelfde draad te behouden wanneer de URL verandert, stel je `urlId` in op een vaste waarde:

[code-example-start config = {urlId: 'podpage-community'}; linesToHighlight = [6]; title = 'FastComments Podpage Code Met een Vaste Draad-ID'; code-example-end]

Gebruik op elke pagina een andere `urlId`-waarde. Pagina's met dezelfde waarde tonen dezelfde reacties. Stel de waarde in voordat de pagina reacties ontvangt, omdat reacties die achtergelaten zijn onder de pagina-URL niet verschijnen onder een nieuwe `urlId`.

Zie de [urlId documentatie](/guide-customizations-and-configuration.html#url-id) voor meer informatie.