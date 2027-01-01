Material for MkDocs bevat het template `partials/comments.html` aan het einde van de pagina-inhoud. De eigen versie van dit bestand in het thema is leeg.

Kopieer de volgende code naar `overrides/partials/comments.html`:

[inline-code-attrs-start title = 'overrides/partials/comments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments %}
  <h2 id="__comments">{{ lang.t("meta.comments") }}</h2>
  <div
    id="fastcomments-widget"
    data-page='{{ {
      "urlId": page.meta.comments_id or "/" ~ page.url,
      "url": page.canonical_url,
      "pageTitle": page.title | striptags
    } | tojson }}'
  ></div>
{% endif %}
[inline-code-end]

Het template genereert een kop, die door het thema wordt vertaald naar de taal van de site, en een lege container. Het `data-page`-attribuut van de container bevat de waarden voor de huidige pagina:

- `urlId` identificeert de commentaardraad van de pagina. Dit is het pad van de pagina binnen de site, bijvoorbeeld `/guide/install/`, of `/` voor de homepage. Een pagina kan een andere waarde instellen met `comments_id`, zoals beschreven in [Pagina's verplaatsen of hernoemen](#mkdocs-moving-pages).
- `url` is de volledige URL van de pagina, gegenereerd vanuit `site_url`.
- `pageTitle` is de titel die voor de pagina wordt weergegeven in de moderatietools.

Het `tojson`-filter escapet de waarden, zodat aanhalingstekens in een titel de markup niet breken. Behoud de enkele aanhalingstekens rond de `data-page`-waarde, omdat de JSON dubbele aanhalingstekens bevat.

`page.url` bevat niet het pad dat is ingesteld in `site_url`. Als je meerdere exemplaren van de documentatie publiceert met hetzelfde FastComments-account, bijvoorbeeld één map per versie, delen pagina's met hetzelfde pad één draad. Om ze te scheiden, voeg je een prefix toe aan de waarde, bijvoorbeeld `"/v2/" ~ page.url`.