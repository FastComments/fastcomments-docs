De widget stuurt zijn verzoeken naar de FastComments-servers, dus commentaaractiviteit verschijnt niet in de verkeersstatistieken of toeglogs van de Pagely-site. Het wordt gerapporteerd in je FastComments-account.

#### Commentaaractiviteit meten

De [Analytics-pagina](https://fastcomments.com/auth/my-account/analytics) rapporteert het volgende voor het account:

- `Users Online`: het aantal bezoekers dat momenteel pagina's bekijkt die de widget bevatten. Deze waarde is live.
- `Top Pages`: de pagina's met de meeste commentaren. `Sort by users online` sorteert de lijst op huidige bezoekers in plaats daarvan.
- `Page Loads`: het aantal keren dat een pagina met de widget werd geopend, per dag.
- `Comments Left`: alle geplaatste commentaren, per dag, inclusief niet-goedgekeurde commentaren en spam.
- `Votes Left`: stemmen op commentaren, per dag.
- `Accounts Created`: commentatoren die voor het eerst op de site hebben gereageerd, en nieuwe SSO-gebruikers, per dag.

De dagelijkse statistieken worden met maximaal één minuut vertraagd. Zie [Site Analytics](/guide-analytics.html#analytics-site).

Het vergelijken van `Comments Left` met `Page Loads` geeft het aandeel van berichtweergaven dat resulteert in een commentaar.

De digest-e-mail die naar beheerders en moderators wordt gestuurd, bevat ook het aantal nieuwe commentaren, goedgekeurde commentaren, spamcommentaren en nieuwe gebruikers voor de periode.

#### Activiteit op de site tonen

De plugin vervangt het WordPress-commentaaraantal dat naast elk bericht in berichtenlijsten wordt getoond door een telling van FastComments. De tellingen worden geladen met één verzoek per pagina nadat de pagina is geladen, dus een gecachte archiefpagina toont actuele tellingen.

Drie widgets tonen activiteit van de hele site. Elk is beschikbaar als shortcode en als widget onder `Appearance > Widgets`:

- `[fastcomments_recent_comments]` toont de meest recente commentaren. Zie [Recent Comments Widget](/guide-installation-wordpress.html#wordpress-recent-comments-widget).
- `[fastcomments_recent_discussions]` toont de berichten met de meest recente commentaaractiviteit. Zie [Recent Discussions Widget](/guide-installation-wordpress.html#wordpress-recent-discussions-widget).
- `[fastcomments_top_pages]` toont de meest becommenteerde berichten. Zie [Top Pages Widget](/guide-installation-wordpress.html#wordpress-top-pages-widget).

Deze widgets laden hun inhoud in de browser, dus ze tonen actuele gegevens op pagina's die vanuit de Pagely-paginacache worden aangeboden.

#### Commentatoren terugbrengen

FastComments informeert commentatoren per e-mail wanneer iemand op hun commentaar reageert of hen noemt. Commentatoren kunnen zich ook abonneren op een bericht en nieuwe commentaren onmiddellijk, in een uurlijkse digest of in een dagelijkse digest ontvangen. Ingelogde commentatoren zien meldingen onder het belpictogram in de widget. Zie [Meldingen](/guide-notifications.html).

Meldingse-mails worden door FastComments verzonden en maken geen gebruik van de e-mailconfiguratie van de WordPress-site.

Nieuwe commentaren, stemmen en antwoorden verschijnen live voor bezoekers die het bericht open hebben, zonder de pagina te herladen.

#### Het aantal stappen om te reageren verminderen

Wanneer de SSO-optie van de plugin is ingeschakeld, kunnen bezoekers die bij WordPress zijn ingelogd reageren met hun WordPress-account en hoeven ze geen apart account aan te maken. SSO wordt ingeschakeld onder `SSO Settings` op de FastComments-pluginpagina. Zie [Alleen-leden-sites (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites) en de opmerkingen over ingelogde gebruikers in de sectie Page Cache van deze handleiding.

#### Peilingen

Met `Enable Polls` ingeschakeld in de widgetaanpassingsinstellingen wordt een peilingsknop toegevoegd aan de commentaarwerkbalk. Resultaten worden live bijgewerkt voor iedereen die het bericht bekijkt. Zie de [Peilingen-documentatie](/guide-polls.html).