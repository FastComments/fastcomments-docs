Ogni pagina ha il proprio thread di commenti. Per impostazione predefinita, il widget identifica il thread tramite l'URL della pagina, quindi lo stesso codice può essere incollato in più di una pagina personalizzata.

Modificare lo slug della pagina, o collegare un dominio personalizzato al sito, cambia l'URL della pagina. La pagina mostrerà quindi un thread nuovo e vuoto. Per mantenere lo stesso thread quando l'URL cambia, impostare `urlId` su un valore fisso:

[code-example-start config = {urlId: 'podpage-community'}; linesToHighlight = [6]; title = 'Codice FastComments Podpage con un ID Thread Fisso'; code-example-end]

Utilizzare un valore di `urlId` diverso su ogni pagina. Le pagine con lo stesso valore mostrano gli stessi commenti. Impostare il valore prima che la pagina riceva commenti, perché i commenti lasciati sotto l'URL della pagina non appariranno sotto un nuovo `urlId`.

Vedere la [documentazione di urlId](/guide-customizations-and-configuration.html#url-id) per maggiori informazioni.