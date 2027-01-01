V korenski mapi vašega projekta (mapa, ki vsebuje `pelicanconf.py`), ustvarite mapo z imenom `theme_overrides`. Znotraj nje ustvarite datoteko z imenom `article.html`:

[inline-code-attrs-start title = 'Lokacije datotek'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Mapo dodajte v `pelicanconf.py`:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

Vrednost mora biti seznam. Pelican išče predloge v navedenih mapah, preden išče mapo `templates` teme.

Relativna pot se razreši glede na mapo, v kateri se izvede ukaz `pelican`, zato zaženite ukaz iz korenske mape projekta.