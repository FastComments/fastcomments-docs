Postavke dodatka nalaze se na `System > Manage > Plugins > Content - FastComments`. Moduli koriste Tenant ID, regiju i SSO postavke dodatka, pa ih je potrebno unijeti samo na tom mjestu.

<div class="screenshot white-bg">
    <div class="title">Postavke dodatka</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="Postavke dodatka" />
</div>

## Kartica Plugin

| Postavka | Opis |
|---|---|
| **Tenant ID** | Vaš FastComments Tenant ID, s [Settings > API/SSO](https://fastcomments.com/auth/my-account/api). Obavezno. |
| **API Secret** | S iste stranice. Potreban za Secure SSO, sinkronizaciju stranica i e-poštu autora. |
| **Data Region** | **United States** za račune na fastcomments.com, **European Union** za račune na eu.fastcomments.com. **Custom** prikazuje polja CDN URL i Site URL za namjensku implementaciju. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments ili Image Chat. Pogledajte Commenting Styles. |
| **Comment Counts in Listings** | Prikazuje broj komentara svakog članka u prikazima kategorije, bloga, istaknutih sadržaja i arhive. |

## Kartica Where to Show

| Postavka | Opis |
|---|---|
| **Who Sees Comments** | Razina pristupa za gledanje koju posjetitelj treba kako bi vidio komentare i brojače. Zadano je Public. |
| **Categories** | Sve kategorije, samo odabrane kategorije ili sve osim odabranih kategorija. Podkategorije se ne uključuju automatski. |

Koristite **Who Sees Comments** za ograničavanje komentara na korisničku grupu. Vlastita postavka **Access** dodatka, u desnom stupcu, mora ostati Public, jer FastComments webhooks dolaze na stranicu kao gost.

Svaki članak može nadjačati ova pravila s svoje FastComments kartice u uređivaču članaka. Pogledajte Per-Article Settings.

## Identifikatori niti

Nita komentara svakog članka identificirana je kao `joomla-article-<id>`, koristeći numerički ID članka, tako da nit ostaje ista kada se naslov, alias ili kategorija članka promijene. URL stranice koji se šalje s niti jest kanonski URL članka, bez parametara za praćenje poput `utm_source`.

<sup>Napomena!</sup> Widget za komentare prikazuje se samo u prikazu pojedinačnog članka. Prikazi kategorije, bloga, istaknutih sadržaja i arhive prikazuju broj komentara kada je **Comment Counts in Listings** uključen.