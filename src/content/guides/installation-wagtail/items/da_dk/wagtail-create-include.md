Opret en skabelon, der kun indeholder widget-koden, så flere sidetyper kan bruge den. I et projekt oprettet med `wagtail start mysite` ligger projektomfattende skabeloner i `mysite/templates/`. Opret `mysite/templates/includes/fastcomments.html` med følgende indhold:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

Erstat `demo` med dit tenant-ID, som vises i [kodesnippet i din FastComments-konto](https://fastcomments.com/auth/my-account/get-acct-code).

Hvis din FastComments-konto er i EU-regionen, skal du indlæse scriptet fra `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` og tilføje `region: 'eu'` til konfigurationsobjektet.

#### Værdier i skabelonen

- `page.pk` er sidens ID. Det bruges som [urlId](/guide-customizations-and-configuration.html#url-id), som identificerer kommentartråden. Tråden forbliver knyttet til siden, når dens slug ændres.
- `fullpageurl` udsender sidens absolutte URL. FastComments bruger den i notifikations-e-mails og moderationslinks.
- `page.title` gemmes sammen med tråden til brug i moderationsværktøjer.

Filteret `stringformat:"s"` udsender ID'et uden talformatering. Med Djangos `USE_THOUSAND_SEPARATOR`-indstilling aktiveret kan `{{ page.pk }}` gengives som `1,234`, hvilket ville ændre trådens identitet. Filteret `escapejs` undtager anførselstegn og andre tegn, så en titel eller URL ikke kan bryde JavaScript-strengen.

#### Sidens hostnavn

Wagtail bygger den absolutte URL ud fra `Hostname` og `Port` på site-posten, som redigeres i Wagtail-admin under `Settings` → `Sites`. Et nyt Wagtail-projekt har en site-post med hostnavnet `localhost`. Sæt hostnavnet til dit domæne, og sæt porten til `443`, hvis sitet bruger HTTPS. Med enhver anden port genererer Wagtail URL'er, der starter med `http://`.

Wagtail returnerer ingen URL for en side, der ikke tilhører nogen site-post. Skabelonen udelader i så fald `url`.

#### Forhåndsvisninger

Wagtail sætter `request.is_preview` til true, når en redaktør forhåndsviser en side, og skabelonen udsender ikke widget'en ved forhåndsvisning. En ny side, der endnu ikke er gemt, har intet ID, så dens forhåndsvisning har ingen tråd at indlæse. Brug den publicerede side til at tjekke widget'en.