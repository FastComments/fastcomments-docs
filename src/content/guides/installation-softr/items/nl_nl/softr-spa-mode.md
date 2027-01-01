Softr Classic apps hebben een single-page application (SPA)-modus onder `Settings`, `Advanced`. Deze staat standaard uit. Wanneer deze aan staat, beweegt de app tussen pagina's zonder de hele pagina te herladen.

In SPA-modus wordt code in de app-level header en footer slechts één keer uitgevoerd, bij de eerste paginalading. Houd de FastComments-code in het Custom Code-blok van elke pagina en verplaats deze niet naar de app-level custom code-instellingen.

Het FastComments-script verwijdert de widget wanneer het element van de pagina wordt verwijderd, dus de snippets in deze handleiding hebben geen opschoningscode nodig.