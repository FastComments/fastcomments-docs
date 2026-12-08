De FastComments Joomla-extensie voegt realtime reacties, live chat, collab chat en image chat toe aan Joomla-artikelen. Het werkt met Joomla 4.4, 5 en 6. Voor Joomla 3-sites, inclusief reacties op K2-items, zie [Joomla 3 en K2](#joomla-3-and-k2).

De extensie is één pakket dat installeert:

- **Content - FastComments**, een plugin die de comment-widget aan artikelen toevoegt en reactietellingen aan artikellijsten
- **FastComments - Widget**, een module die reacties, live chat, collab chat of image chat op elke pagina plaatst
- **FastComments - Recent Comments**-, **Recent Discussions**- en **Top Pages**-modules
- een gedeelde bibliotheek die de plugin en modules gebruiken

<div class="screenshot white-bg">
    <div class="title">Reacties onder een Joomla-artikel</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Reacties onder een Joomla-artikel" />
</div>

## Installeer het pakket

1. Download `pkg_fastcomments-<version>.zip` van de [laatste release](https://github.com/FastComments/fastcomments-joomla/releases/latest). Gebruik het pakket-ZIP, niet de "Source code"-archieven, die niet installeerbaar zijn.
2. Ga in de Joomla-administrator naar `System > Install > Extensions`.
3. Sleep op het tabblad `Upload Package File` de ZIP erin.

Het installatieprogramma controleert de Joomla- en PHP-versies, installeert alle onderdelen van het pakket en activeert de plugin. Het bevestigingsbericht linkt naar de plugin-instellingen.

## Updates

Het pakket registreert de FastComments-updateserver. Nieuwe versies verschijnen onder `System > Update > Extensions` en worden geïnstalleerd zoals elke andere Joomla-update. Instellingen blijven bewaard bij updates.

<sup>Let op!</sup> De extensie is alleen afhankelijk van de Joomla-kern. Er zijn geen andere extensies of bibliotheken te installeren.