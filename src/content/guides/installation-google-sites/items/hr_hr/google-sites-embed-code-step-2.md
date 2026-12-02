Zalijepite sljedeći kod u okvir za ugradbeni kod, a zatim kliknite **Next** i **Insert**.

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'FastComments kod za Google Sites'; code-example-end]

Promijenite dvije istaknute vrijednosti za svaku stranicu:

- `urlId` identificira nit komentara. Koristite drugačiju vrijednost na svakoj stranici, na primjer `'about-page'` ili `'contact-page'`. Stranice koje koriste isti `urlId` prikazuju istu nit.
- `url` je objavljena adresa stranice. Koristi se za poveznice na stranicu, na primjer u e-pošti s obavijestima.

Google Sites izvršava ugradbeni kod u zasebnom okviru posluženom s Googleove domene, a ne na adresi stranice vaše web-lokacije. Bez `urlId`, widget koristi adresu tog okvira, koja se mijenja između učitavanja stranica, pa nit ne bi bila ponovno pronađena. Postavite `urlId` u svakoj ugradbi.