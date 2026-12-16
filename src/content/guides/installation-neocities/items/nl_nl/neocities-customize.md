Styling- en widgetopties worden beschreven in de [Customization Documentation](/guide-customizations-and-configuration.html).

Opties die in code worden ingesteld, gaan in het object dat wordt doorgegeven aan `window.FastCommentsUI`. Opties die geen code vereisen, kunnen worden ingesteld in de [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget).

## Donkere achtergronden

De widget detecteert een donkere pagina-achtergrond en schakelt over naar lichte tekst. Als de detectie niet overeenkomt met het ontwerp van de site, stel dan `hasDarkBackground` in de code in. Zie [Supporting Dark Backgrounds](/guide-customizations-and-configuration.html#has-dark-background).

## Aangepaste CSS

De widget wordt gerenderd binnen een iframe, dus de CSS-bestanden van de Neocities-site zijn er niet op van toepassing. Voeg stijlen voor de widget toe onder `Custom CSS` in de Widget Customization UI, of geef ze door met de `customCSS`-optie. Zie [Custom Styling](/guide-customizations-and-configuration.html#custom-css).

Om de standaardstijlen van de widget te verwijderen en deze te stylen vanuit een lege basis, zie [Disabling All Default Styles](/guide-customizations-and-configuration.html#no-styles).