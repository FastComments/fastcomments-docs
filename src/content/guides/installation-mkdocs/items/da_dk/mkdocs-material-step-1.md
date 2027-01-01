I rodmappen af dit projekt (mappen der indeholder `mkdocs.yml`), opret følgende mapper og tomme filer:

[inline-code-attrs-start title = 'Filplaceringer'; type = 'text'; isFunctional = false; inline-code-attrs-end]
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

Tilføj følgende indstillinger til `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Flet disse indstillinger med dem, der allerede findes i filen. Hvis `custom_dir` allerede er sat, skal du bruge den eksisterende mappe i stedet for `overrides`.

- `site_url` er den adresse, som sitet udgives på. MkDocs bruger den til at generere den fulde URL for hver side, hvilket FastComments bruger til links i notifikations-e-mails og på modereringssiden. Instant loading (`navigation.instant`) kræver den også.
- `custom_dir` er mappen, der indeholder template-overskrivelser. Filer i den erstatter temafiler med samme sti.
- `extra_javascript` stier er relative til `docs`-mappen.