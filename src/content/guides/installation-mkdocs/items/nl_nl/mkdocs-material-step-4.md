De template uit Stap 2 toont de widget op pagina's waar de `comments` eigenschap `true` is.

#### Eén pagina

Voeg `comments: true` toe aan de front matter bovenaan het Markdown-bestand van de pagina:

[inline-code-attrs-start title = 'Pagina front matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### Alle pagina's in een map

De meta plugin past front matter toe op elke pagina in een map en de submappen ervan. Deze is inbegrepen bij Material for MkDocs 9.6.0 en later. Schakel deze in via `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs schakelt de `search` plugin standaard alleen in wanneer de `plugins` instelling ontbreekt, dus vermeld `search` expliciet om de zoekbalk te behouden.

Maak een bestand genaamd `.meta.yml` in de map, bijvoorbeeld `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

Om reacties uit te schakelen voor één pagina in de map, stel je `comments: false` in de front matter van die pagina in.

#### Alle pagina's

Om reacties op elke pagina te tonen zonder de meta plugin, vervang je de eerste regel van `overrides/partials/comments.html` door het volgende:

[inline-code-attrs-start title = 'Voorwaarde voor alle pagina\'s'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

Pagina's die `comments: false` in hun front matter instellen tonen de widget niet. De post-overzichtspagina's die door de blog plugin worden gegenereerd, gebruiken een template dat de comments partial niet bevat, dus de widget verschijnt op blogposts en niet op de overzichtspagina's.

#### Bekijk de site voorbeeld

Start de lokale server met `mkdocs serve` en open een pagina waarop reacties zijn ingeschakeld. De widget verschijnt onder de pagina-inhoud.

De lokale preview en de gepubliceerde site gebruiken dezelfde `urlId` voor een pagina, dus reacties die in de preview worden geplaatst, worden toegevoegd aan de thread van de gepubliceerde pagina.