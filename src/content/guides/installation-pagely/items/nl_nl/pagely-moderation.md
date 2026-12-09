Reacties worden gemodereerd op de FastComments [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) pagina in plaats van het `Comments` scherm in de WordPress admin. De FastComments plugin pagina in de WordPress admin linkt hiernaartoe. De volledige referentie is de [Moderatie gids](/guide-moderation.html).

#### Kiezen hoeveel er wordt beoordeeld

Het aantal reacties dat beoordeeld moet worden hangt af van de goedkeuringsinstellingen op de [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings) pagina:

- `Automatically Approve Comments` toont reacties zodra ze zijn geplaatst, tenzij ze als spam worden gedetecteerd. Met deze instelling uit, wordt elke reactie verborgen totdat een moderator deze goedkeurt.
- `Only Auto Approve For Approved Users` vereist alleen goedkeuring van de eerste reactie van een reageerder. Nadat een van hun reacties is goedgekeurd, worden hun latere reacties zonder beoordeling getoond.
- `Only Auto Approve Verified Comments` vereist alleen goedkeuring voor reacties van reageerders die hun e-mailadres niet hebben geverifieerd.
- `Automatically Un-Approve Flagged Comments` verbergt een reactie nadat deze is gemarkeerd door het aantal lezers dat je instelt, zodat lezers een reactie kunnen verwijderen voordat een moderator deze ziet.

Deze instellingen worden beschreven in [How Approvals Work](/guide-moderation.html#moderation-approvals) en [Flagging](/guide-moderation.html#flagging).

#### De wachtrij doorwerken

- Bulkacties keuren alle geselecteerde reacties goed, verwijderen ze, markeren ze als spam of markeren ze als beoordeeld. `Select All` kan worden uitgebreid naar elke reactie die overeenkomt met het huidige filter, niet alleen de reacties op de huidige pagina. Zie [Bulk Actions](/guide-moderation.html#bulk-actions).
- Een reageerder kan worden verbannen via een van hun reacties, op e-mailadres of op IP-adres, permanent of met een shadow ban. Zie [Banning Users](/guide-moderation.html#banning-users).
- De moderatiepagina heeft [sneltoetsen](/guide-moderation.html#keyboard-shortcuts), [filters](/guide-moderation.html#filters) en [zoeken](/guide-moderation.html#search).
- Schuttingtaal wordt automatisch gemaskeerd met een woordenlijst die je kunt bewerken. Zie [Masking Profanity](/guide-moderation.html#profanity-mask).

Moderatieacties worden direct toegepast op bezoekers die de pagina open hebben staan. Er is geen Pagely cache purge nodig, omdat reacties geen deel uitmaken van de gecachte HTML.

#### Modereren via e-mail

Beheerders en moderators kunnen dagelijks, wekelijks of maandelijks een digest e-mail ontvangen. De digest bevat de drie meest recente reacties die beoordeeld moeten worden. Elk item bevat links om het goed te keuren, als spam te markeren of het te openen voor een antwoord, zonder eerst in te loggen. De frequentie wordt ingesteld op de [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications) pagina. Zie [Moderation Via Email](/guide-moderation.html#moderation-via-email).

Deze e-mails worden door FastComments verzonden en maken geen gebruik van de e-mailconfiguratie van de WordPress site.

#### Modereren vanuit de post

Een moderator die is ingelogd kan actie ondernemen op een reactie vanuit de reactiedraad op de post zelf: vastpinnen, bewerken, verwijderen, verwijderen en de reageerder verbannen, goedkeuren of verbergen, en markeren als spam of geen spam. `Close Thread` in het menu bovenaan het reactiegebied stopt nieuwe reacties op die post. Zie [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget).

Een post met `Allow comments` uitgeschakeld in de WordPress editor toont de bestaande reacties als alleen-lezen.

#### Het werk delen

- Moderators worden toegevoegd met een naam en een e-mailadres op de [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) pagina. Ze hebben geen WordPress account nodig op de Pagely site. Zie [Adding Moderators](/guide-moderation.html#moderators-adding).
- Wanneer de SSO-optie van de plugin is ingeschakeld, worden WordPress gebruikers ingelogd op de comment widget met hun WordPress account. Voeg je WordPress beheerders toe aan [Users & Administrators](https://fastcomments.com/auth/my-account/users) en je moderators aan Comment Moderators met dezelfde e-mailadressen.
- De moderators pagina toont, per moderator, het aantal goedgekeurde, beoordeelde, verwijderde, bewerkte en als spam gemarkeerde reacties, en het aantal verbannen gebruikers. Zie [Moderator Stats](/guide-moderation.html#moderator-stats).
- [Moderation Groups](/guide-moderation.html#moderation-groups) beperken welke reacties een moderator ziet.

#### Geautomatiseerde en beheerde moderatie

[AI Agents](/guide-ai-agents.html) reageren op gebeurtenissen zoals een nieuwe reactie of een drempelwaarde voor markeringen en kunnen spam markeren, gebruikers verbannen en antwoorden schrijven. Elke agent begint in dry run modus, waarin deze de acties registreert die het zou ondernemen zonder ze uit te voeren.

[Human Moderation Services](/guide-moderation.html#human-moderation-services) is moderatie van jouw wachtrij door FastComments moderators volgens jouw richtlijnen.