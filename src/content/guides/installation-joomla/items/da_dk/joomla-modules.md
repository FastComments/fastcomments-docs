Pakken installerer fire modultyper. Joomla placerer dem ikke på nogen side, før du gør det.

| Modul | Beskrivelse |
|---|---|
| **FastComments - Widget** | Kommentarer, live chat, collab chat eller billedchat på enhver side. |
| **FastComments - Recent Comments** | De seneste kommentarer på tværs af dit site. |
| **FastComments - Recent Discussions** | Siderne med den seneste diskussionsaktivitet. |
| **FastComments - Top Pages** | Dine mest kommenterede sider. |

## Tilføj et modul

1. Gå til `Content > Site Modules` og klik på `New`.
2. Vælg et af `FastComments - ...`-modulerne.
3. Vælg en template-position, f.eks. en sidebar.
4. Brug **Menu Assignment** og **Access** til at vælge, hvilke sider det vises på, og hvem der kan se det.
5. Gem.

Modulerne bruger pluginnets Tenant ID, region og SSO-indstillinger. Recent Comments, Recent Discussions og Top Pages kan angive deres eget Tenant ID, og Recent Comments og Recent Discussions angiver antallet af viste elementer (1 til 50). Fanen Advanced har Layout-, Module Class- og Caching-mulighederne fra kerne-modulerne.

<div class="screenshot white-bg">
    <div class="title">Recent Comments i en Sidebar</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="Recent Comments i en Sidebar" />
</div>

## Widget-modul

<div class="screenshot white-bg">
    <div class="title">Widget-modul opsat som site-dækkende Live Chat</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Widget-modul opsat som site-dækkende Live Chat" />
</div>

| Indstilling | Beskrivelse |
|---|---|
| **Widget** | Kommentarer, Live Chat, Collab Chat, Collab Chat + Kommentarer eller Billedchat. |
| **Thread Identifier** | Tom giver hver side sin egen tråd: en artikelside bruger artikelns tråd, andre sider bruger deres URL. En værdi gør, at alle sider, modulet vises på, deler den tråd, f.eks. `site-chat` for en site-dækkende live chat. |
| **Content Selector** | For Collab Chat og Billedchat en CSS-selector for det element, der skal tilknyttes. |

Widget-modulet placerer FastComments på sider, som pluginnet ikke dækker, f.eks. kontaktsider, kategorisider og tredjepartskomponenter. På en artikelside kan det tilføje en anden widget til artikelns tråd, f.eks. en live chat ved siden af pluginnets kommentarer. Det gentager ikke en widget, som siden allerede viser for den samme tråd, så et Comments-modul på en artikel, hvor pluginnet viser kommentarer, renderer intet.