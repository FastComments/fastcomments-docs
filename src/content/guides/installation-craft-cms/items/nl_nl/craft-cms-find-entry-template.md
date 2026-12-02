Secties voor kanalen en structuur geven hun items URL's via de instelling `Entry URI Format`. Wanneer Craft een verzoek aan een item koppelt, rendert het de toegewezen `Template` van de sectie en biedt die template een `entry` variabele aan.

1. Ga in het controlepaneel naar `Settings` → `Sections`.
2. Klik op de sectie waarvan de items reacties moeten hebben, bijvoorbeeld een blogkanaal.
3. Noteer het pad in de instelling `Template` van de sectie. Het templatebestand bevindt zich in de map `templates/` van het project.

Het toevoegen van de widget aan deze template beperkt reacties tot items in die sectie. Om reacties toe te voegen aan items in meerdere secties, herhaal je de volgende stap in de template van elke sectie, of voeg je de widget toe aan een gedeelde layout zoals beschreven in [De widget toevoegen aan een gedeelde layout](#craft-cms-shared-layout).