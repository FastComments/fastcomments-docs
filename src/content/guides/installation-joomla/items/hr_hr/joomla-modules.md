Paket instalira četiri vrste modula. Joomla ih ne postavlja ni na jednu stranicu dok to ne učinite.

| Modul | Opis |
|---|---|
| **FastComments - Widget** | Komentari, live chat, collab chat ili image chat na bilo kojoj stranici. |
| **FastComments - Recent Comments** | Najnoviji komentari na cijeloj vašoj stranici. |
| **FastComments - Recent Discussions** | Stranice s najnovijom aktivnošću rasprava. |
| **FastComments - Top Pages** | Vaše stranice s najviše komentara. |

## Dodavanje modula

1. Idite na `Content > Site Modules` i kliknite `New`.
2. Odaberite jedan od modula `FastComments - ...`.
3. Odaberite poziciju predloška, npr. bočnu traku.
4. Koristite **Menu Assignment** i **Access** za odabir stranica na kojima se prikazuje i tko ga vidi.
5. Spremite.

Moduli koriste Tenant ID, regiju i SSO postavke dodatka. Recent Comments, Recent Discussions i Top Pages mogu postaviti vlastiti Tenant ID, a Recent Comments i Recent Discussions postavljaju broj prikazanih stavki (1 do 50). Kartica Advanced sadrži opcije Layout, Module Class i Caching kao kod osnovnih modula.

<div class="screenshot white-bg">
    <div class="title">Recent Comments u bočnoj traci</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="Recent Comments u bočnoj traci" />
</div>

## Widget modul

<div class="screenshot white-bg">
    <div class="title">Widget modul postavljen kao live chat za cijelu stranicu</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Widget modul postavljen kao live chat za cijelu stranicu" />
</div>

| Postavka | Opis |
|---|---|
| **Widget** | Komentari, Live Chat, Collab Chat, Collab Chat + Komentari ili Image Chat. |
| **Thread Identifier** | Prazno znači da svaka stranica ima vlastitu nit: stranica članka koristi nit članka, ostale stranice koriste svoj URL. Vrijednost znači da sve stranice na kojima se modul prikazuje dijele tu nit, npr. `site-chat` za live chat na razini cijele stranice. |
| **Content Selector** | Za Collab Chat i Image Chat, CSS selektor elementa na koji se veže. |

Widget modul postavlja FastComments na stranice koje dodatak ne pokriva, poput kontaktnih stranica, stranica kategorija i komponenti trećih strana. Na stranici članka može dodati drugačiji widget na nit članka, npr. live chat uz komentare dodatka. Ne ponavlja widget koji stranica već prikazuje za istu nit, pa modul Komentari na članku gdje dodatak već prikazuje komentare ne prikazuje ništa.