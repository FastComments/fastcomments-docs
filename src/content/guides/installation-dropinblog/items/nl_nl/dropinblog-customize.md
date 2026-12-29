Styling- en widgetopties worden beschreven in de [Customization Documentation](/guide-customizations-and-configuration.html).

Opties die in code worden ingesteld, gaan in het object binnen `window.fcConfigs` in de Smart Snippet, naast `tenantId`. Opties die geen code vereisen, kunnen worden ingesteld in de [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget), zonder de snippet te bewerken.

## Donkere Achtergronden

De widget detecteert een donkere pagina-achtergrond en schakelt over naar lichte tekst. Als de detectie niet overeenkomt met het ontwerp van de blog, stel dan `hasDarkBackground` in de code in. Zie [Supporting Dark Backgrounds](/guide-customizations-and-configuration.html#has-dark-background).

## Aangepaste CSS

De widget wordt gerenderd binnen een iframe, dus de blogontwerpinstellingen in DropInBlog en de CSS van je website zijn er niet op van toepassing. Voeg stijlen voor de widget toe onder `Custom CSS` in de Widget Customization UI, of geef ze door met de `customCSS`-optie. Zie [Custom Styling](/guide-customizations-and-configuration.html#custom-css).