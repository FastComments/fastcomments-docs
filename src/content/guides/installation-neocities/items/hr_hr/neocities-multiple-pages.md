Isti kod može se zalijepiti nepromijenjen u svaku stranicu koja treba komentare. Svaka stranica dobiva svoju nit komentara, identificiranu adresom stranice.

Neocities poslužuje HTML datoteku bez nastavka `.html` i preusmjerava `/about.html` na `/about`. Stranica stoga ima jednu adresu i jednu nit.

Neocities nema predloške stranica, pa se kod dodaje svakoj HTML datoteci posebno. Stranica izgrađena statičkim generatorom i prenesena na Neocities može smjestiti kod jednom u layout datoteku generatora.

## Očuvanje niti kada se datoteka preimenuje

Preimenovanje ili premještanje datoteke mijenja adresu stranice. Stranica tada prikazuje novu, praznu nit, a postojeći komentari ostaju vezani uz staru adresu.

Da komentari ostanu vezani uz stranicu bez obzira na naziv datoteke, postavite fiksni `urlId`:

[inline-code-attrs-start title = 'Neocities FastComments kod s fiksnim urlId'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Koristite drugačiji `urlId` na svakoj stranici. Stranice koje koriste isti `urlId` prikazuju istu nit. Pogledajte [Kako su komentari vezani uz stranice i članke](/guide-customizations-and-configuration.html#url-id) za detalje.