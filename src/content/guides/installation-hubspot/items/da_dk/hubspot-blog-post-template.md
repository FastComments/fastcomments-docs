En blogpost-skabelon med kode (en skabelonfil annoteret med `templateType: blog_post`) kan rendere widgetten med HubL. Denne metode sætter `urlId` til postens ID, som forbliver det samme, når postens URL-slug ændres.

Oprettelse og redigering af skabeloner i design manager kræver tilladelsen Design tools i HubSpot.

1. I din HubSpot-konto skal du gå til `Content` > `Design Manager`. Hvis din konto viser en `More`-menu, skal du gå til `More` > `Content` > `Design Manager`.
2. I finderen skal du klikke på den blogpost-skabelon, som din blog bruger. Skabelonen vises i kodeeditoren.
3. Find den blok, der outputter HubSpot-kommentar-modulet. I HubSpots boilerplate-tema ser det sådan ud:

[inline-code-attrs-start title = 'HubSpot Comments Module i en blogpost-skabelon'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

4. Erstat den blok med uddraget nedenfor. Hvis skabelonen ikke har en kommentarblok, skal du tilføje uddraget efter det element, der outputter `content.post_body`.

[inline-code-attrs-start title = 'HubSpot Blog Post Template Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

5. Brug `Preview`-dropdownmenuen til at kontrollere skabelonen, og klik derefter på `Publish changes`.

Erstat `demo` med dit tenant-ID, som vises i [kodestumpen i din FastComments-konto](https://fastcomments.com/auth/my-account/get-acct-code).

Uddraget bruger disse HubL-variabler:

- `content.id`: det unikke ID for blogposten. Det bruges som [urlId](/guide-customizations-and-configuration.html#url-id), så hver post har sin egen tråd.
- `content.absolute_url`: den fulde URL for posten. FastComments bruger den til at linke til posten fra notifikations-e-mails og moderationssiden.
- `content.name`: postens titel, som gemmes sammen med tråden til brug i moderatorværktøjer.

Filtret `escape_js` escaper værdierne, så anførselstegn i en titel eller URL ikke ødelægger JavaScript-strengen.

Hvis blogpost-skabelonen tilhører et tema, der ikke kan redigeres direkte, f.eks. et tema installeret fra HubSpot-markedspladsen, beskriver HubSpots [dokumentation om child themes](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes), hvordan man opretter et child theme og tilsidesætter forældertemaets skabeloner. Antallet af child themes, en konto kan have, afhænger af dens HubSpot-abonnement.