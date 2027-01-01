U korijenskoj mapi vašeg projekta (mapa koja sadrži `mkdocs.yml`), stvorite sljedeće mape i prazne datoteke:

[inline-code-attrs-start title = 'Lokacije datoteka'; type = 'text'; isFunctional = false; inline-code-attrs-end]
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

Dodajte sljedeće postavke u `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Spojite ove postavke s onima koje se već nalaze u datoteci. Ako je `custom_dir` već postavljen, koristite postojeću mapu umjesto `overrides`.

- `site_url` je adresa na koju je stranica objavljena. MkDocs je koristi za generiranje potpunog URL-a svake stranice, što FastComments koristi za poveznice u e-porukama s obavijestima i na stranici za moderaciju. Također je potrebna za trenutno učitavanje (`navigation.instant`).
- `custom_dir` je mapa koja sadrži prilagodbe predložaka. Datoteke u njoj zamjenjuju datoteke teme s istim putem.
- Putanje u `extra_javascript` relativne su u odnosu na mapu `docs`.