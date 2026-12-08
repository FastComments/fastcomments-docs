FastComments Joomla ekstenzija dodaje komentare u stvarnom vremenu, live chat, collab chat i image chat Joomla člancima. Radi s Joomla 5 i Joomla 6.

Ekstenzija je jedan paket koji instalira:

- **Content - FastComments**, dodatak (plugin) koji dodaje widget za komentare člancima i brojače komentara na liste članaka
- **FastComments - Widget**, modul koji postavlja komentare, live chat, collab chat ili image chat na bilo koju stranicu
- **FastComments - Recent Comments**, **Recent Discussions** i **Top Pages** module
- zajedničku biblioteku koju dodatak i moduli koriste

<div class="screenshot white-bg">
    <div class="title">Komentari ispod Joomla članka</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Komentari ispod Joomla članka" />
</div>

## Instalacija paketa

1. Preuzmite `pkg_fastcomments-<version>.zip` s [najnovijeg izdanja](https://github.com/FastComments/fastcomments-joomla/releases/latest). Koristite ZIP paket, a ne "Source code" arhive, koje nisu instalabilne.
2. U Joomla administraciji idite na `System > Install > Extensions`.
3. Na kartici `Upload Package File` ubacite ZIP datoteku.

Instalacijski program provjerava Joomla i PHP verzije, instalira sve dijelove paketa i omogućuje dodatak. Poruka potvrde vodi na postavke dodatka.

## Ažuriranja

Paket registrira FastComments update poslužitelj. Nove verzije pojavljuju se pod `System > Update > Extensions` i instaliraju se kao svako drugo Joomla ažuriranje. Postavke se čuvaju kroz ažuriranja.

<sup>Napomena!</sup> Ekstenzija ovisi samo o Joomla coreu. Nema drugih ekstenzija ili biblioteka za instalirati.