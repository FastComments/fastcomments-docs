I rodmappen af dit projekt (mappen der indeholder `pelicanconf.py`), opret en mappe med navnet `theme_overrides`. Indeni opretter du en fil med navnet `article.html`:

[inline-code-attrs-start title = 'Filplaceringer'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Tilføj mappen til `pelicanconf.py`:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

Værdien skal være en liste. Pelican søger i de angivne mapper efter skabeloner, før den søger i temaets `templates` mappe.

En relativ sti løses ud fra den mappe, hvorfra `pelican`-kommandoen køres, så kør kommandoen fra projektets rodmappe.