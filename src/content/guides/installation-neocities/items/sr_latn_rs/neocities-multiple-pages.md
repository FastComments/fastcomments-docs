Isti kod se može nalepiti nepromenjen na svaku stranicu koja treba da ima komentare. Svaka stranica dobija svoju nit komentara, identifikovanu adresom stranice.

Neocities servira HTML fajl bez ekstenzije `.html` i preusmerava `/about.html` na `/about`. Stranica stoga ima jednu adresu i jednu nit.

Neocities nema šablone stranica, pa se kod dodaje svakom HTML fajlu posebno. Sajt koji je napravljen pomoću generatora statičkih sajtova i otpremljen na Neocities može da postavi kod jednom u layout fajlu generatora.

## Zadržavanje niti kada se fajl preimenuje

Preimenovanje ili premeštanje fajla menja adresu stranice. Stranica tada prikazuje novu, praznu nit, a postojeći komentari ostaju vezani za staru adresu.

Da biste komentare zadržali vezane za stranicu bez obzira na ime fajla, postavite fiksni `urlId`:

[inline-code-attrs-start title = 'Neocities FastComments kod sa fiksnim urlId'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Koristite različit `urlId` na svakoj stranici. Stranice koje koriste isti `urlId` prikazuju istu nit. Pogledajte [Kako su komentari vezani za stranice i članke](/guide-customizations-and-configuration.html#url-id) za detalje.