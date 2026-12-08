Podešavanja dodatka se nalaze na `System > Manage > Plugins > Content - FastComments`. Moduli koriste Tenant ID, region i SSO podešavanja dodatka, tako da je ovo jedino mesto gde treba da se unesu.

<div class="screenshot white-bg">
    <div class="title">Podešavanja dodatka</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="Podešavanja dodatka" />
</div>

## Kartica Plugin

| Podešavanje | Opis |
|---|---|
| **Tenant ID** | Vaš FastComments Tenant ID, sa [Settings > API/SSO](https://fastcomments.com/auth/my-account/api). Obavezno. |
| **API Secret** | Sa iste stranice. Potrebno za Secure SSO, sinhronizaciju stranica i email adrese autora. |
| **Data Region** | **United States** za naloge na fastcomments.com, **European Union** za naloge na eu.fastcomments.com. **Custom** prikazuje polja CDN URL i Site URL za namenski deployment. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments ili Image Chat. Pogledajte Commenting Styles. |
| **Comment Counts in Listings** | Prikazuje broj komentara svakog članka u prikazima kategorije, bloga, istaknutih sadržaja i arhive. |

## Kartica Where to Show

| Podešavanje | Opis |
|---|---|
| **Who Sees Comments** | Nivo pristupa za pregled koji posetilac treba da ima da bi video komentare i brojače. Podrazumevano Public. |
| **Categories** | Sve kategorije, samo izabrane kategorije, ili sve osim izabranih kategorija. Podkategorije se ne uključuju automatski. |

Koristite **Who Sees Comments** da ograničite komentare na korisničku grupu. Sopstveno podešavanje **Access** dodatka, u desnoj koloni, mora ostati Public, jer FastComments webhookovi dolaze na sajt kao gost.

Svaki članak može da zameni ova pravila sa svoje FastComments kartice u editoru članka. Pogledajte Per-Article Settings.

## Identifikatori niti komentara

Nit komentara svakog članka se identifikuje kao `joomla-article-<id>`, koristeći numerički ID članka, tako da nit ostaje ista kada se naslov, alias ili kategorija članka promene. URL stranice koji se šalje uz nit je kanonički URL članka, bez parametara za praćenje kao što je `utm_source`.

<sup>Napomena!</sup> Vidžet za komentare se prikazuje samo na prikazu pojedinačnog članka. Prikazi kategorije, bloga, istaknutih sadržaja i arhive prikazuju broj komentara kada je **Comment Counts in Listings** uključeno.