Svaka stranica ima svoju nit komentara. Prema zadanim postavkama, widget identificira nit prema URL-u stranice, tako da se isti kod može zalijepiti u više prilagođenih stranica.

Promjena sluga stranice ili povezivanje prilagođene domene sa stranicom mijenja URL stranice. Stranica tada prikazuje novu, praznu nit. Kako biste zadržali istu nit kada se URL promijeni, postavite `urlId` na fiksnu vrijednost:

[code-example-start config = {urlId: 'podpage-community'}; linesToHighlight = [6]; title = 'FastComments Podpage Kod s Fiksnim ID-om Niti'; code-example-end]

Koristite različitu vrijednost `urlId` na svakoj stranici. Stranice s istom vrijednošću prikazuju iste komentare. Postavite vrijednost prije nego što stranica primi komentare, jer komentari ostavljeni pod URL-om stranice ne pojavljuju se pod novim `urlId`.

Pogledajte [dokumentaciju za urlId](/guide-customizations-and-configuration.html#url-id) za više informacija.