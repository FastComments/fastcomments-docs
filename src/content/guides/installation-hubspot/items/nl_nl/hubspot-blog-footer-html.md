Het tabblad `Templates` van de bloginstellingen bevat de secties `Header HTML` en `Footer HTML`. HubSpot voert de Footer HTML uit via de HubL-variabele `standard_footer_includes`, die pagina- en blogsjablonen vóór het afsluitende `</body>`-label moeten plaatsen. Code die daar wordt toegevoegd, wordt op elke post uitgevoerd zonder dat het blogpostsjabloon bewerkt hoeft te worden.

1. Klik in uw HubSpot-account op het instellingenpictogram in de bovenste navigatiebalk.
2. Ga in de linkerzijbalk naar `Content` > `Blog`.
3. Als het account meer dan één blog heeft, selecteer dan de blog in het vervolgkeuzemenu `Current view`.
4. Klik op het tabblad `Templates`.
5. Selecteer `Use custom header/footer HTML for blog posts`. Zonder deze optie geldt de Footer HTML ook voor de blogoverzichtspagina, die dan een eigen commentaardraad zou tonen.
6. Plak het onderstaande fragment in de footer HTML voor blogposts.
7. Klik op `Save` linksonder.

[inline-code-attrs-start title = 'HubSpot Blog Footer HTML Fragment'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // The widget is inserted after the first element matching this selector.
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

Vervang `demo` door uw tenant-ID, die wordt weergegeven in het [codefragment in uw FastComments-account](https://fastcomments.com/auth/my-account/get-acct-code).

Het script plaatst de widget na het eerste `<article>`-element op de pagina. Als uw blogpostsjabloon de post niet in een `<article>`-element wikkelt, stel dan `afterSelector` in op een CSS-selector die overeenkomt met het element waarop de opmerkingen moeten volgen, zoals de container van de postinhoud. Als geen enkel element overeenkomt, wordt de widget toegevoegd aan het einde van het `<main>`-element, of aan het einde van de pagina als er geen `<main>`-element is.

Als er al een element met de ID `fastcomments-widget` op de pagina bestaat, rendert het script de widget in dat element.

`urlId` wordt ingesteld op het paginapad, zodat elke post zijn eigen commentaardraad heeft, en queryparameters of een ander domein geen aparte draad creëren. Het wijzigen van de URL-slug van een post verandert het pad, waardoor een nieuwe, lege draad voor die post wordt gestart. De methode met een [gecodeerd blogpostsjabloon](#hubspot-blog-post-template) identificeert draden in plaats daarvan op post-ID.