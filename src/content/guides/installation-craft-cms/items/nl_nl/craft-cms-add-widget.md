Open het entry-sjabloon en voeg de volgende code toe op de plek waar de reacties moeten verschijnen, meestal na de body van het entry.

[inline-code-attrs-start title = 'Craft CMS Entry Template Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ entry.id }}',
        url: '{{ entry.url|e('js') }}',
        pageTitle: '{{ entry.title|e('js') }}'
    });
</script>
[inline-code-end]

Vervang `demo` door je tenant ID, die wordt weergegeven in de [code snippet in je FastComments account](https://fastcomments.com/auth/my-account/get-acct-code).

Als het sjabloon een layout uitbreidt met `{% extends %}`, plaats de code dan binnen het `{% block %}` dat de pagina-inhoud weergeeft. Twig staat niet toe dat een sjabloon dat een ander sjabloon uitbreidt, inhoud buiten blokken weergeeft.

De snippet gebruikt deze entry-eigenschappen:

- `entry.id`: het element-ID van het entry. Het wordt gebruikt als [urlId](/guide-customizations-and-configuration.html#url-id), zodat de thread aan het entry gekoppeld blijft wanneer de slug of de `Entry URI Format` van de sectie verandert.
- `entry.url`: de volledige URL van het entry. FastComments gebruikt deze om vanaf notificatie-e-mails en de moderatiepagina naar het entry te linken.
- `entry.title`: de titel van het entry, opgeslagen bij de thread voor gebruik in moderatietools.

Het `e('js')`-filter escapet de waarden zodat aanhalingstekens in een titel of URL de JavaScript-string niet breken.

Sla het sjabloon op en laad een entry uit de sectie. De reactie-widget verschijnt op de plek waar de code is toegevoegd.