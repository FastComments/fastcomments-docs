In de hoofdmap van je project (de map die `mkdocs.yml` bevat), maak je de volgende mappen en lege bestanden aan:

[inline-code-attrs-start title = 'Bestandslocaties'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  mkdocs.yml
  docs/
    index.md
    javascripts/
      fastcomments.js
  overrides/
    partials/
      comments.html
[inline-code-end]

Voeg de volgende instellingen toe aan `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Voeg deze instellingen samen met de instellingen die al in het bestand staan. Als `custom_dir` al is ingesteld, gebruik dan de bestaande map in plaats van `overrides`.

- `site_url` is het adres waarop de site wordt gepubliceerd. MkDocs gebruikt het om de volledige URL van elke pagina te genereren, wat FastComments gebruikt voor links in notificatie-e-mails en op de moderatiepagina. Instant loading (`navigation.instant`) vereist dit ook.
- `custom_dir` is de map die template-overschrijvingen bevat. Bestanden daarin vervangen themabestanden met hetzelfde pad.
- `extra_javascript` paden zijn relatief ten opzichte van de `docs` map.