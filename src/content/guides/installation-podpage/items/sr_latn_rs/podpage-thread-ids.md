Svaka stranica ima svoju nit komentara. Podrazumevano, vidžet identifikuje nit preko URL adrese stranice, tako da se isti kod može nalepiti na više od jedne prilagođene stranice.

Promena slug-a stranice ili povezivanje prilagođenog domena sa sajtom menja URL stranice. Stranica tada prikazuje novu, praznu nit. Da biste zadržali istu nit kada se URL promeni, postavite `urlId` na fiksnu vrednost:

[code-example-start config = {urlId: 'podpage-community'}; linesToHighlight = [6]; title = 'FastComments Podpage Kod Sa Fiksnim ID-om Nita'; code-example-end]

Koristite različitu vrednost `urlId` na svakoj stranici. Stranice sa istom vrednošću prikazuju iste komentare. Postavite vrednost pre nego što stranica primi komentare, jer komentari ostavljeni pod URL-om stranice ne prikazuju se pod novim `urlId`.

Pogledajte [urlId dokumentaciju](/guide-customizations-and-configuration.html#url-id) za više informacija.