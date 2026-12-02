Prilepite naslednjo kodo v polje za vdelano kodo, nato kliknite **Next** in **Insert**.

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'Koda FastComments za Google Sites'; code-example-end]

Za vsako stran spremenite dve označeni vrednosti:

- `urlId` identificira nit komentarjev. Na vsaki strani uporabite drugačno vrednost, na primer `'about-page'` ali `'contact-page'`. Strani, ki uporabljajo isti `urlId`, prikazujejo isto nit.
- `url` je objavljeni naslov strani. Uporablja se za povezave do strani, na primer v e-poštnih obvestilih.

Google Sites izvaja vdelano kodo v ločenem okvirju, ki se streže z Google domene, ne na naslovu strani vašega spletnega mesta. Brez `urlId` pripomoček uporabi naslov tega okvirja, ki se med nalaganjem strani spreminja, zato niti ne bi bila ponovno najdena. Nastavite `urlId` v vsaki vdelani kodi.