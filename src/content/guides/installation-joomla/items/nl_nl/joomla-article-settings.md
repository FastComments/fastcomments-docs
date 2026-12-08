De plugin voegt een **FastComments** tabblad toe aan de artikelbewerker in de beheerdersomgeving en aan de voorkant van de site.

<div class="screenshot white-bg">
    <div class="title">FastComments Tabblad in de Artikelbewerker</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-article-tab.webp" alt="FastComments Tabblad in de Artikelbewerker" />
</div>

| Instelling | Beschrijving |
|---|---|
| **Comments** | **Use plugin settings** past de categorieregels van de plugin toe. **Show** en **Hide** overschrijven deze voor dit artikel. |
| **Thread Identifier** | Leeg gebruikt `joomla-article-<id>`. Stel een waarde in om een andere thread te gebruiken. |

Een aangepaste Thread Identifier heeft twee toepassingen:

- **Een geïmporteerde thread behouden.** Als reacties vanuit een ander systeem zijn geïmporteerd onder een andere identifier, zoals de oude URL van het artikel, voer die identifier in om de geïmporteerde reacties op het artikel te tonen.
- **Een thread delen tussen artikelen.** Artikelen met dezelfde identifier tonen dezelfde reacties. Wanneer een van deze wordt verwijderd, laat de paginasynchronisatie de gedeelde thread intact.