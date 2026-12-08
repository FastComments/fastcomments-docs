De plugin-instellingen bevinden zich op `System > Manage > Plugins > Content - FastComments`. De modules gebruiken de Tenant ID, regio en SSO-instellingen van de plugin, dus dit is de enige plek waar ze ingevoerd hoeven te worden.

<div class="screenshot white-bg">
    <div class="title">Plugin-instellingen</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="Plugin-instellingen" />
</div>

## Plugin-tabblad

| Instelling | Beschrijving |
|---|---|
| **Tenant ID** | Je FastComments Tenant ID, te vinden op [Settings > API/SSO](https://fastcomments.com/auth/my-account/api). Verplicht. |
| **API Secret** | Van dezelfde pagina. Nodig voor Secure SSO, paginasynchronisatie en e-mails van auteurs. |
| **Data Region** | **United States** voor accounts op fastcomments.com, **European Union** voor accounts op eu.fastcomments.com. **Custom** toont de velden CDN URL en Site URL voor een dedicated deployment. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments, of Image Chat. Zie Commenting Styles. |
| **Comment Counts in Listings** | Toont het aantal reacties per artikel in categorie-, blog-, uitgelichte- en archiefweergaven. |

## Where to Show-tabblad

| Instelling | Beschrijving |
|---|---|
| **Who Sees Comments** | Het toegangsniveau dat een bezoeker nodig heeft om reacties en aantallen te zien. Standaard Public. |
| **Categories** | Alle categorieën, alleen de geselecteerde categorieën, of alle categorieën behalve de geselecteerde. Subcategorieën worden niet automatisch meegenomen. |

Gebruik **Who Sees Comments** om reacties te beperken tot een gebruikersgroep. De eigen **Access**-instelling van de plugin, in de rechterkolom, moet Public blijven, omdat FastComments-webhooks de site als gast bereiken.

Elk artikel kan deze regels overschrijven via zijn FastComments-tabblad in de artikeleditor. Zie Per-Article Settings.

## Thread-identificaties

De reactiethread van elk artikel wordt geïdentificeerd door `joomla-article-<id>`, waarbij de numerieke ID van het artikel wordt gebruikt, zodat de thread hetzelfde blijft wanneer de titel, alias of categorie van het artikel verandert. De pagina-URL die met de thread wordt meegestuurd is de canonieke URL van het artikel, zonder trackingparameters zoals `utm_source`.

<sup>Let op!</sup> De reactiewidget wordt alleen weergegeven op de weergave van een enkel artikel. Categorie-, blog-, uitgelichte- en archiefweergaven tonen een aantal reacties wanneer **Comment Counts in Listings** is ingeschakeld.