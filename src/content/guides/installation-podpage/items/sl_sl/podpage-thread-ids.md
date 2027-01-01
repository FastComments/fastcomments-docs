Vsaka stran ima svojo nit komentarjev. Privzeto widget identificira nit po URL-ju strani, zato lahko isto kodo prilepite na več kot eno prilagojeno stran.

Sprememba slug-a strani ali povezava prilagojene domene na spletno mesto spremeni URL strani. Stran nato prikaže novo, prazno nit. Če želite ob spremembi URL-ja obdržati isto nit, nastavite `urlId` na fiksno vrednost:

[code-example-start config = {urlId: 'podpage-community'}; linesToHighlight = [6]; title = 'FastComments Podpage koda s fiksnim ID-jem niti'; code-example-end]

Uporabite drugačno vrednost `urlId` na vsaki strani. Strani z isto vrednostjo prikazujejo iste komentarje. Vrednost nastavite, preden stran prejme komentarje, saj komentarji, objavljeni pod URL-jem strani, ne bodo prikazani pod novim `urlId`.

Za več informacij glejte [dokumentacijo urlId](/guide-customizations-and-configuration.html#url-id).