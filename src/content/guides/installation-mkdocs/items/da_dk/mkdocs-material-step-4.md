Skabelonen fra Trin 2 viser widgetten på sider, hvor `comments`-egenskaben er `true`.

#### Én side

Tilføj `comments: true` til front matter øverst i sidens Markdown-fil:

[inline-code-attrs-start title = 'Sidens front matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### Alle sider i en mappe

Meta-pluginet anvender front matter på alle sider i en mappe og dens undermapper. Det er inkluderet med Material for MkDocs 9.6.0 og nyere. Aktivér det i `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs aktiverer `search`-pluginet som standard kun, når `plugins`-indstillingen er fraværende, så angiv `search` eksplicit for at beholde søgefeltet.

Opret en fil med navnet `.meta.yml` i mappen, for eksempel `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

For at slå kommentarer fra på en enkelt side i mappen, sæt `comments: false` i den sides front matter.

#### Alle sider

For at vise kommentarer på alle sider uden meta-pluginet, skal du erstatte den første linje i `overrides/partials/comments.html` med følgende:

[inline-code-attrs-start title = 'Betingelse for alle sider'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

Sider, der sætter `comments: false` i deres front matter, viser ikke widgetten. Blogpluginets opslagsider bruger en skabelon, der ikke inkluderer comments-partialen, så widgetten vises på blogindlæg og ikke på opslagssiderne.

#### Forhåndsvis sitet

Start den lokale server med `mkdocs serve` og åbn en side, hvor kommentarer er aktiveret. Widgetten vises under sidens indhold.

Den lokale forhåndsvisning og det publicerede site bruger den samme `urlId` for en side, så kommentarer, der skrives i forhåndsvisningen, tilføjes til tråden for den publicerede side.