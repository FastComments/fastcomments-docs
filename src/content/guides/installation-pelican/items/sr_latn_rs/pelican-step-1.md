U korenskom folderu vašeg projekta (folder koji sadrži `pelicanconf.py`), napravite folder pod nazivom `theme_overrides`. Unutar njega napravite fajl pod nazivom `article.html`:

[inline-code-attrs-start title = 'Lokacije fajlova'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Dodajte folder u `pelicanconf.py`:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

Vrednost mora biti lista. Pelican pretražuje navedene foldere za šablone pre nego što pretražuje `templates` folder teme.

Relativna putanja se razrešava iz foldera u kojem se pokreće komanda `pelican`, pa pokrenite komandu iz korenskog foldera projekta.