Paket instalira četiri tipa modula. Joomla ih ne postavlja ni na jednu stranicu dok to vi ne uradite.

| Modul | Opis |
|---|---|
| **FastComments - Widget** | Komentari, live chat, collab chat ili image chat na bilo kojoj stranici. |
| **FastComments - Recent Comments** | Najnoviji komentari na celom sajtu. |
| **FastComments - Recent Discussions** | Stranice sa najnovijom aktivnošću diskusija. |
| **FastComments - Top Pages** | Vaše stranice sa najviše komentara. |

## Dodavanje modula

1. Idite na `Content > Site Modules` i kliknite `New`.
2. Izaberite jedan od `FastComments - ...` modula.
3. Izaberite poziciju šablona, na primer sidebar.
4. Koristite **Menu Assignment** i **Access** da izaberete na kojim stranicama se prikazuje i ko ga vidi.
5. Sačuvajte.

Moduli koriste Tenant ID, region i SSO podešavanja iz dodataka (plugin). Recent Comments, Recent Discussions i Top Pages mogu da postave svoj Tenant ID, a Recent Comments i Recent Discussions podešavaju broj prikazanih stavki (1 do 50). Tab Advanced sadrži opcije Layout, Module Class i Caching kao kod osnovnih modula.

<div class="screenshot white-bg">
    <div class="title">Recent Comments u sidebaru</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="Recent Comments u sidebaru" />
</div>

## Widget modul

<div class="screenshot white-bg">
    <div class="title">Widget modul podešen kao live chat za ceo sajt</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Widget modul podešen kao live chat za ceo sajt" />
</div>

| Podešavanje | Opis |
|---|---|
| **Widget** | Comments, Live Chat, Collab Chat, Collab Chat + Comments ili Image Chat. |
| **Thread Identifier** | Prazno polje daje svakoj stranici sopstvenu nit: stranica članka koristi nit članka, a ostale stranice koriste svoj URL. Vrednost čini da sve stranice na kojima se modul prikazuje dele tu nit, na primer `site-chat` za live chat na celom sajtu. |
| **Content Selector** | Za Collab Chat i Image Chat, CSS selektor elementa na koji se veže. |

Widget modul postavlja FastComments na stranice koje dodatak (plugin) ne pokriva, kao što su kontakt stranice, stranice kategorija i komponente trećih strana. Na stranici članka može da doda drugačiji widget na nit članka, na primer live chat pored komentara dodatka. Ne ponavlja widget koji stranica već prikazuje za istu nit, pa Comments modul na članku gde dodatak prikazuje komentare ne renderuje ništa.