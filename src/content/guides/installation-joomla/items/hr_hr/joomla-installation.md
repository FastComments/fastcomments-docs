FastComments Joomla ekstenzija dodaje komentare u stvarnom vremenu, live chat, collab chat i image chat Joomla člancima. Radi s Joomla 4.4, 5 i 6. Za Joomla 3 stranice, uključujući komentare na K2 stavkama, pogledajte [Joomla 3 i K2](#joomla-3-and-k2).

Ekstenzija je jedan paket koji instalira:

- **Content - FastComments**, dodatak (plugin) koji dodaje widget za komentare člancima i brojače komentara listama članaka
- **FastComments - Widget**, modul koji postavlja komentare, live chat, collab chat ili image chat na bilo koju stranicu
- **FastComments - Recent Comments**, **Recent Discussions** i **Top Pages** module
- zajedničku biblioteku koju dodatak i moduli koriste

<div class="screenshot white-bg">
    <div class="title">Komentari ispod Joomla članka</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Komentari ispod Joomla članka" />
</div>

## Instalacija paketa

1. Preuzmite `pkg_fastcomments-<version>.zip` s [najnovijeg izdanja](https://github.com/FastComments/fastcomments-joomla/releases/latest). Koristite ZIP paket, a ne "Source code" arhive, koje se ne mogu instalirati.
2. U Joomla administraciji idite na `System > Install > Extensions`.
3. Na kartici `Upload Package File` ubacite ZIP datoteku.

Instalacijski program provjerava Joomla i PHP verzije, instalira sve dijelove paketa i omogućuje dodatak. Poruka potvrde vodi do postavki dodatka.

## Ažuriranja

Paket registrira FastComments update poslužitelj. Nove verzije pojavljuju se pod `System > Update > Extensions` i instaliraju se kao bilo koje drugo Joomla ažuriranje. Postavke se čuvaju između ažuriranja.

<sup>Napomena!</sup> Ekstenzija ovisi samo o Joomla coreu. Nema drugih ekstenzija ili biblioteka za instalirati.