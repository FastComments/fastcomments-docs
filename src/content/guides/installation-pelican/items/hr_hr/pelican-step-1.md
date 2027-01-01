U korijenskoj mapi vašeg projekta (mapa koja sadrži `pelicanconf.py`), stvorite mapu pod nazivom `theme_overrides`. Unutar nje stvorite datoteku pod nazivom `article.html`:

[inline-code-attrs-start title = 'Lokacije datoteka'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Dodajte mapu u `pelicanconf.py`:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

Vrijednost mora biti lista. Pelican pretražuje navedene mape za predloške prije nego što pretraži mapu `templates` teme.

Relativna putanja rješava se u odnosu na mapu u kojoj se izvršava naredba `pelican`, pa pokrenite naredbu iz korijenske mape projekta.