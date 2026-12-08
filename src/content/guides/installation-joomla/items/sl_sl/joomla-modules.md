Paket namesti štiri vrste modulov. Joomla jih ne postavi na nobeno stran, dokler tega ne storite sami.

| Modul | Opis |
|---|---|
| **FastComments - Widget** | Komentarji, klepet v živo, sodelovalni klepet ali klepet s slikami na kateri koli strani. |
| **FastComments - Recent Comments** | Najnovejši komentarji po vsem vašem spletnem mestu. |
| **FastComments - Recent Discussions** | Strani z najnovejšo aktivnostjo v razpravah. |
| **FastComments - Top Pages** | Vaše najbolj komentirane strani. |

## Dodajanje modula

1. Pojdite na `Content > Site Modules` in kliknite `New`.
2. Izberite enega od modulov `FastComments - ...`.
3. Izberite položaj predloge, na primer stransko vrstico.
4. Uporabite **Menu Assignment** in **Access**, da izberete strani, na katerih se prikazuje, in kdo ga vidi.
5. Shranite.

Moduli uporabljajo Tenant ID, regijo in nastavitve SSO vtičnika. Recent Comments, Recent Discussions in Top Pages lahko nastavijo svoj Tenant ID, Recent Comments in Recent Discussions pa število prikazanih elementov (1 do 50). Zavihek Advanced vsebuje možnosti Layout, Module Class in Caching osnovnih modulov.

<div class="screenshot white-bg">
    <div class="title">Recent Comments v stranski vrstici</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="Recent Comments v stranski vrstici" />
</div>

## Modul Widget

<div class="screenshot white-bg">
    <div class="title">Modul Widget nastavljen kot klepet v živo za celo spletno mesto</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Modul Widget nastavljen kot klepet v živo za celo spletno mesto" />
</div>

| Nastavitev | Opis |
|---|---|
| **Widget** | Komentarji, klepet v živo, sodelovalni klepet, sodelovalni klepet + komentarji ali klepet s slikami. |
| **Thread Identifier** | Prazna vrednost daje vsaki strani svojo nit: stran članka uporablja nit članka, druge strani pa svoj URL. Vrednost pomeni, da vse strani, na katerih se modul prikazuje, delijo to nit, na primer `site-chat` za klepet v živo za celo spletno mesto. |
| **Content Selector** | Za sodelovalni klepet in klepet s slikami CSS izbirnik elementa, na katerega se pritrdi. |

Modul Widget postavi FastComments na strani, ki jih vtičnik ne pokriva, na primer kontaktne strani, strani kategorij in komponente tretjih oseb. Na strani članka lahko k niti članka doda drugačen widget, na primer klepet v živo poleg komentarjev vtičnika. Ne ponovi widgeta, ki ga stran že prikazuje za isto nit, zato modul Comments na članku, kjer vtičnik prikazuje komentarje, ne izriše ničesar.