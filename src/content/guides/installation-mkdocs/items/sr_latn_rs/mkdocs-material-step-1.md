U korenskom folderu vašeg projekta (folder koji sadrži `mkdocs.yml`), kreirajte sledeće foldere i prazne fajlove:

[inline-code-attrs-start title = 'Lokacije fajlova'; type = 'text'; isFunctional = false; inline-code-attrs-end]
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

Dodajte sledeća podešavanja u `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Spojite ova podešavanja sa onima koja su već u fajlu. Ako je `custom_dir` već postavljen, koristite postojeći folder umesto `overrides`.

- `site_url` je adresa na kojoj je sajt objavljen. MkDocs je koristi za generisanje pune URL adrese svake stranice, koju FastComments koristi za linkove u emailovima sa notifikacijama i na stranici za moderaciju. Instant učitavanje (`navigation.instant`) takođe zahteva ovo podešavanje.
- `custom_dir` je folder koji sadrži izmene šablona. Fajlovi u njemu zamenjuju fajlove teme sa istom putanjom.
- Putanje u `extra_javascript` su relativne u odnosu na `docs` folder.