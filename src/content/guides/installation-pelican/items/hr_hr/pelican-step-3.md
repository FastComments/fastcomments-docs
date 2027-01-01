Generirajte stranicu i pokrenite lokalni poslužitelj iz korijenske mape projekta:

[inline-code-attrs-start title = 'Pregled stranice'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

Otvorite članak na `http://localhost:8000/`. Widget se pojavljuje ispod članka.

Opcija `--autoreload` prati sadržaj, datoteku postavki i temu. Ne prati mape u `THEME_TEMPLATES_OVERRIDES`, pa ponovno pokrenite naredbu nakon uređivanja `theme_overrides/article.html`.

#### SITEURL u razvoju i produkciji

Projekt stvoren s `pelican-quickstart` ima dvije datoteke postavki:

- `pelicanconf.py` koristi se za lokalni razvoj i postavlja `SITEURL = ""`. Predložak tada izostavlja `url`, a widget koristi adresu stranice u pregledniku.
- `publishconf.py` koristi se za objavljenu stranicu. Postavite `SITEURL` u ovoj datoteci na adresu stranice, uključujući `https://` i bez kosog crta na kraju.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` uvozi postavke iz `pelicanconf.py`, pa `THEME_TEMPLATES_OVERRIDES` ne treba ponavljati.

Generirajte produkcijsku verziju stranice s `publishconf.py`, a zatim implementirajte mapu `output` svojim uobičajenim tijekom rada:

[inline-code-attrs-start title = 'Generiranje produkcijske stranice'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

`urlId` članka isti je u obje verzije, pa se komentari objavljeni u lokalnom pregledu dodaju u nit objavljenog članka.