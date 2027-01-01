V korenski mapi vašega projekta (mapa, ki vsebuje `mkdocs.yml`), ustvarite naslednje mape in prazne datoteke:

[inline-code-attrs-start title = 'Lokacije datotek'; type = 'text'; isFunctional = false; inline-code-attrs-end]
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

Dodajte naslednje nastavitve v `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Združite te nastavitve s tistimi, ki so že v datoteki. Če je `custom_dir` že nastavljen, uporabite obstoječo mapo namesto `overrides`.

- `site_url` je naslov, na katerem je objavljeno spletno mesto. MkDocs ga uporablja za generiranje polnega URL-ja vsake strani, kar FastComments uporablja za povezave v e-poštnih obvestilih in na strani za moderiranje. Takojšnje nalaganje (`navigation.instant`) to prav tako zahteva.
- `custom_dir` je mapa, ki vsebuje preglasitve predlog. Datoteke v njej nadomestijo datoteke teme z isto potjo.
- Poti v `extra_javascript` so relativne glede na mapo `docs`.