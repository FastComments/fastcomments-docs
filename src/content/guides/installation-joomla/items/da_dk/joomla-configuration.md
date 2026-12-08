Pluginindstillingerne findes under `System > Manage > Plugins > Content - FastComments`. Modulerne bruger pluginnets Tenant ID, region og SSO-indstillinger, så dette er det eneste sted, de skal indtastes.

<div class="screenshot white-bg">
    <div class="title">Pluginindstillinger</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="Pluginindstillinger" />
</div>

## Fanen Plugin

| Indstilling | Beskrivelse |
|---|---|
| **Tenant ID** | Dit FastComments Tenant ID, fra [Settings > API/SSO](https://fastcomments.com/auth/my-account/api). Påkrævet. |
| **API Secret** | Fra samme side. Nødvendig til Secure SSO, sidesynkronisering og forfatter-e-mails. |
| **Data Region** | **United States** for konti på fastcomments.com, **European Union** for konti på eu.fastcomments.com. **Custom** viser felterne CDN URL og Site URL til en dedikeret installation. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments eller Image Chat. Se Commenting Styles. |
| **Comment Counts in Listings** | Viser hver artikels kommentartælling i kategori-, blog-, fremhævede- og arkivvisninger. |

## Fanen Where to Show

| Indstilling | Beskrivelse |
|---|---|
| **Who Sees Comments** | Det visningsadgangsniveau, en besøgende skal have for at se kommentarer og tællinger. Standard er Public. |
| **Categories** | Alle kategorier, kun de valgte kategorier eller alle undtagen de valgte kategorier. Underkategorier inkluderes ikke automatisk. |

Brug **Who Sees Comments** til at begrænse kommentarer til en brugergruppe. Pluginnets egen **Access**-indstilling i højre kolonne skal forblive Public, da FastComments-webhooks tilgår sitet som gæst.

Hver artikel kan tilsidesætte disse regler fra sin FastComments-fane i artikelredigeringsværktøjet. Se Per-Article Settings.

## Trådidentifikatorer

Hver artikels kommentartråd identificeres af `joomla-article-<id>`, som bruger artikelns numeriske ID, så tråden forbliver den samme, når artikelns titel, alias eller kategori ændres. Side-URL'en, der sendes med tråden, er artikelns kanoniske URL uden sporingsparametre som `utm_source`.

<sup>Bemærk!</sup> Kommentar-widgettet vises kun på visningen af en enkelt artikel. Kategori-, blog-, fremhævede- og arkivvisninger viser en kommentartælling, når **Comment Counts in Listings** er slået til.