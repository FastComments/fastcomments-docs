Nalepite sledeći kod u polje za embed kod, a zatim kliknite **Next** i **Insert**.

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'FastComments kod za Google Sites'; code-example-end]

Promenite dve istaknute vrednosti za svaku stranicu:

- `urlId` identifikuje nit komentara. Koristite različitu vrednost na svakoj stranici, na primer `'about-page'` ili `'contact-page'`. Stranice koje koriste isti `urlId` prikazuju istu nit.
- `url` je objavljena adresa stranice. Koristi se za linkove ka stranici, na primer u e-porukama sa obaveštenjima.

Google Sites izvršava embed kod u posebnom okviru koji se servira sa Google domena, a ne sa adrese stranice vašeg sajta. Bez `urlId`, vidžet koristi adresu tog okvira, koja se menja između učitavanja stranica, pa nit ne bi bila ponovo pronađena. Podesite `urlId` u svakom embedu.