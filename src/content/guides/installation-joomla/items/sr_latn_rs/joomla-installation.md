FastComments Joomla ekstenzija dodaje komentare u realnom vremenu, live chat, collab chat i image chat Joomla člancima. Radi sa Joomla 4.4, 5 i 6. Za Joomla 3 sajtove, uključujući komentare na K2 stavkama, pogledajte [Joomla 3 i K2](#joomla-3-and-k2).

Ekstenzija je jedan paket koji instalira:

- **Content - FastComments**, plugin koji dodaje widget za komentare člancima i brojače komentara listama članaka
- **FastComments - Widget**, modul koji postavlja komentare, live chat, collab chat ili image chat na bilo koju stranicu
- **FastComments - Recent Comments**, **Recent Discussions** i **Top Pages** module
- deljenu biblioteku koju plugin i moduli koriste

<div class="screenshot white-bg">
    <div class="title">Komentari ispod Joomla članka</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Komentari ispod Joomla članka" />
</div>

## Instalacija paketa

1. Preuzmite `pkg_fastcomments-<version>.zip` sa [najnovijeg izdanja](https://github.com/FastComments/fastcomments-joomla/releases/latest). Koristite ZIP paket, a ne "Source code" arhive, koje nisu instalabilne.
2. U Joomla administratoru, idite na `System > Install > Extensions`.
3. Na tabu `Upload Package File`, prevucite ZIP fajl.

Instalater proverava Joomla i PHP verzije, instalira sve delove paketa i omogućava plugin. Poruka o potvrdi sadrži link ka podešavanjima plugina.

## Ažuriranja

Paket registruje FastComments update server. Nove verzije se pojavljuju pod `System > Update > Extensions` i instaliraju se kao bilo koje drugo Joomla ažuriranje. Podešavanja se čuvaju između ažuriranja.

<sup>Napomena!</sup> Ekstenzija zavisi samo od Joomla core-a. Nema drugih ekstenzija ili biblioteka za instalaciju.