Een HTML-widget die in de header of footer van een Duda-site wordt geplaatst, verschijnt op alle pagina's van de site.

Open de site in de Duda-editor. Klik in het zijpaneel op `Add` en vervolgens op `Elements`. Zoek naar `HTML` en sleep de HTML-widget naar een rij of kolom van de sitefooter.

Klik met de rechtermuisknop op de widget en selecteer `Edit Content`. In flexmodus of Editor 2.0 opent u de contenteditor via het zwevende menu van de widget. Plak de volgende code in de contenteditor:

[code-example-start config = {}; title = 'FastComments Duda Code voor alle pagina\'s'; code-example-end]

Publiceer de site. Elke pagina heeft zijn eigen commentaardraad, omdat de widget de draad identificeert aan de hand van de pagina-URL.

De widget verschijnt ook op pagina's waar geen reacties gewenst zijn, zoals een contactpagina. Om reacties alleen op geselecteerde pagina's weer te geven, gebruikt u in plaats daarvan de [specifieke pagina](#duda-page-step-1) methode.