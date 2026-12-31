De Smart Snippet werkt op sites die DropInBlog toevoegen via de JS-embed, de `Blog Script` en `Blog Container` uit `Code & Layout` in DropInBlog. Dit is de aanbevolen methode, omdat DropInBlog de commentarsectie direct na de postinhoud plaatst.

Een site die de JS-embed gebruikt, kan in plaats daarvan de FastComments-code aan de eigen pagina toevoegen, naast de DropInBlog-code. Gebruik dit wanneer de commentarsectie buiten de blogcontainer geplaatst moet worden, bijvoorbeeld in een deel van de paginalay-out dat DropInBlog niet rendert. Gebruik niet beide methoden, anders wordt de commentarsectie twee keer toegevoegd.

DropInBlog toont de postlijst en elke post op dezelfde pagina, en opent een post door `?p=` en de slug van de post aan het adres toe te voegen. De volgende code laadt de commentarsectie alleen wanneer het adres `?p=` bevat, zodat de postlijst en de categorypagina's er geen tonen. Als de blog DropInBlog's SEO Supercharger gebruikt voor schone post-URL's, bevatten de adressen geen `?p=`, gebruik dan in plaats daarvan de Smart Snippet.

Plak de code in de HTML van de blogpagina, direct na de `Blog Container`:

[inline-code-attrs-start title = 'DropInBlog JS Embed Met FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

De eerste regel is de `Blog Container` die al op de pagina staat. Laat de `Blog Script` van DropInBlog waar die is.

Met deze methode verschijnt de commentarsectie onder alles wat DropInBlog voor de post rendert, inclusief de `Back to Blog`-link en de gerelateerde posts. Om deze direct na de postinhoud te tonen, gebruik je de Smart Snippet.