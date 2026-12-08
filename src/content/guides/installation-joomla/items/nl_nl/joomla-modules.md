Het pakket installeert vier moduletypen. Joomla plaatst ze niet op een pagina totdat jij dat doet.

| Module | Beschrijving |
|---|---|
| **FastComments - Widget** | Reacties, live chat, collab chat of image chat op elke pagina. |
| **FastComments - Recent Comments** | De nieuwste reacties op je hele site. |
| **FastComments - Recent Discussions** | De pagina's met de nieuwste discussieactiviteit. |
| **FastComments - Top Pages** | Je meest becommentarieerde pagina's. |

## Een module toevoegen

1. Ga naar `Content > Site Modules` en klik op `New`.
2. Kies een van de `FastComments - ...` modules.
3. Kies een templatepositie, zoals een sidebar.
4. Gebruik **Menu Assignment** en **Access** om te kiezen op welke pagina's de module verschijnt en wie deze ziet.
5. Sla op.

De modules gebruiken de Tenant ID, regio en SSO-instellingen van de plugin. Recent Comments, Recent Discussions en Top Pages kunnen hun eigen Tenant ID instellen, en Recent Comments en Recent Discussions stellen het aantal weer te geven items in (1 tot 50). Het tabblad Advanced bevat de opties Layout, Module Class en Caching van kernmodules.

<div class="screenshot white-bg">
    <div class="title">Recent Comments in een Sidebar</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="Recent Comments in een Sidebar" />
</div>

## Widget-module

<div class="screenshot white-bg">
    <div class="title">Widget-module Ingesteld als Sitewide Live Chat</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Widget-module Ingesteld als Sitewide Live Chat" />
</div>

| Instelling | Beschrijving |
|---|---|
| **Widget** | Comments, Live Chat, Collab Chat, Collab Chat + Comments, of Image Chat. |
| **Thread Identifier** | Leeg geeft elke pagina zijn eigen thread: een artikelpagina gebruikt de thread van het artikel, andere pagina's gebruiken hun URL. Een waarde zorgt ervoor dat elke pagina waarop de module verschijnt die thread deelt, zoals `site-chat` voor een sitewide live chat. |
| **Content Selector** | Voor Collab Chat en Image Chat, een CSS-selector voor het element waaraan gekoppeld wordt. |

De Widget-module plaatst FastComments op pagina's die de plugin niet dekt, zoals contactpagina's, categoriewpagina's en componenten van derden. Op een artikelpagina kan het een andere widget toevoegen aan de thread van het artikel, zoals een live chat naast de reacties van de plugin. Het herhaalt geen widget die de pagina al toont voor dezelfde thread, dus een Comments-module op een artikel waar de plugin reacties toont, rendert niets.