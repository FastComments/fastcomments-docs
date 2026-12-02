Een blogpostsjabloon met code (een sjabloonbestand geannoteerd met `templateType: blog_post`) kan de widget met HubL renderen. Deze methode stelt `urlId` in op de post-ID, die hetzelfde blijft wanneer de URL-slug van de post verandert.

Het maken en bewerken van sjablonen in de design manager vereist de Design tools-machtiging in HubSpot.

1. Ga in je HubSpot-account naar `Content` > `Design Manager`. Als je account een `More`-menu toont, ga dan naar `More` > `Content` > `Design Manager`.
2. Klik in de finder op de blogpostsjabloon die door je blog wordt gebruikt. Het sjabloon wordt in de code-editor weergegeven.
3. Zoek het blok dat de HubSpot-commentsmodule uitvoert. In HubSpot's boilerplate-thema ziet het er als volgt uit:

[inline-code-attrs-start title = 'HubSpot Comments Module in een Blogpostsjabloon'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. Vervang dat blok door het onderstaande fragment. Als het sjabloon geen comments-blok heeft, voeg het fragment dan toe na het element dat `content.post_body` uitvoert.

[inline-code-attrs-start title = 'HubSpot Blogpostsjabloon Fragment'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. Gebruik de `Preview`-dropdown om het sjabloon te controleren en klik vervolgens op `Publish changes`.

Vervang `demo` door je tenant-ID, die wordt weergegeven in de [codefragment in je FastComments-account](https://fastcomments.com/auth/my-account/get-acct-code).

Het fragment gebruikt deze HubL-variabelen:

- `content.id`: de unieke ID van de blogpost. Deze wordt gebruikt als de [urlId](/guide-customizations-and-configuration.html#url-id), zodat elke post zijn eigen thread heeft.
- `content.absolute_url`: de volledige URL van de post. FastComments gebruikt deze om vanuit notificatie-e-mails en de moderatiepagina naar de post te linken.
- `content.name`: de titel van de post, opgeslagen bij de thread voor gebruik in moderatietools.

Het `escape_js`-filter escapet de waarden zodat aanhalingstekens in een titel of URL de JavaScript-string niet breken.

Als het blogpostsjabloon deel uitmaakt van een thema dat niet direct kan worden bewerkt, zoals een thema dat is geïnstalleerd vanuit de HubSpot-marktplaats, beschrijft HubSpot's [child themes-documentatie](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes) hoe je een child theme maakt en de sjablonen van het hoofdthema overschrijft. Het aantal child themes dat een account kan hebben, hangt af van het HubSpot-abonnement.