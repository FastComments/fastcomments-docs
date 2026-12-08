Nastavitve vtičnika so na `System > Manage > Plugins > Content - FastComments`. Moduli uporabljajo Tenant ID vtičnika, regijo in nastavitve SSO, zato je to edino mesto, kjer jih je treba vnesti.

<div class="screenshot white-bg">
    <div class="title">Nastavitve vtičnika</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="Nastavitve vtičnika" />
</div>

## Zavihek Plugin

| Nastavitev | Opis |
|---|---|
| **Tenant ID** | Vaš FastComments Tenant ID, iz [Settings > API/SSO](https://fastcomments.com/auth/my-account/api). Obvezno. |
| **API Secret** | Iz iste strani. Potrebno za Secure SSO, sinhronizacijo strani in e-pošte avtorjev. |
| **Data Region** | **United States** za račune na fastcomments.com, **European Union** za račune na eu.fastcomments.com. **Custom** prikaže polji CDN URL in Site URL za namensko namestitev. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments ali Image Chat. Glejte Commenting Styles. |
| **Comment Counts in Listings** | Prikazuje število komentarjev vsakega članka v pogledih kategorije, bloga, izpostavljenih in arhiva. |

## Zavihek Where to Show

| Nastavitev | Opis |
|---|---|
| **Who Sees Comments** | Raven dostopa za ogled, ki jo obiskovalec potrebuje za ogled komentarjev in števcev. Privzeto Public. |
| **Categories** | Vse kategorije, samo izbrane kategorije ali vse razen izbranih kategorij. Podkategorije niso vključene samodejno. |

Uporabite **Who Sees Comments** za omejitev komentarjev na uporabniško skupino. Lastna nastavitev **Access** vtičnika, v desni stolpcu, mora ostati Public, ker FastComments webhooks dosežejo spletno mesto kot gost.

Vsak članek lahko preglasi ta pravila v svojem zavihku FastComments v urejevalniku člankov. Glejte Per-Article Settings.

## Identifikatorji niti

Nit komentarjev vsakega članka je identificirana z `joomla-article-<id>`, pri čemer se uporablja številčni ID članka, tako da nit ostane enaka, ko se spremeni naslov, alias ali kategorija članka. URL strani, poslan z nito, je kanonični URL članka, brez parametrov sledenja, kot je `utm_source`.

<sup>Opomba!</sup> Pripomoček za komentarje se prikaže samo v pogledu posameznega članka. Pogledi kategorije, bloga, izpostavljenih in arhiva prikazujejo število komentarjev, ko je vklopljena možnost **Comment Counts in Listings**.