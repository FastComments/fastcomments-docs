Isto kodo lahko neoprej prilepite na vsako stran, ki potrebuje komentarje. Vsaka stran dobi svojo nit komentarjev, ki jo določa naslov strani.

Neocities streže datoteko HTML brez končnice `.html` in preusmeri `/about.html` na `/about`. Stran ima torej en naslov in eno nit.

Neocities nima predlog strani, zato se koda doda vsaki datoteki HTML posebej. Spletno mesto, zgrajeno s statičnim generatorjem in naloženo na Neocities, lahko kodo vstavi le enkrat v generatorjevo datoteko postavitve.

## Ohranjanje niti, ko se datoteka preimenuje

Preimenovanje ali premikanje datoteke spremeni naslov strani. Stran nato prikaže novo, prazno nit, obstoječi komentarji pa ostanejo pripeti staremu naslovu.

Da komentarji ostanejo pripeti strani ne glede na ime njene datoteke, nastavite fiksni `urlId`:

[inline-code-attrs-start title = 'Neocities FastComments koda s fiksnim urlId'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Uporabite drugačen `urlId` na vsaki strani. Strani, ki uporabljajo isti `urlId`, prikazujejo isto nit. Za podrobnosti glejte [Kako so komentarji povezani s stranmi in članki](/guide-customizations-and-configuration.html#url-id).