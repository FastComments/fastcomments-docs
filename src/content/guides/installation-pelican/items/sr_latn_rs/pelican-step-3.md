Generišite sajt i pokrenite lokalni server iz korenskog foldera projekta:

[inline-code-attrs-start title = 'Pregledaj sajt'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

Otvorite članak na `http://localhost:8000/`. Vidžet se pojavljuje ispod članka.

Opcija `--autoreload` prati sadržaj, fajl sa podešavanjima i temu. Ne prati foldere u `THEME_TEMPLATES_OVERRIDES`, pa ponovo pokrenite komandu nakon izmene `theme_overrides/article.html`.

#### SITEURL u razvoju i produkciji

Projekat kreiran pomoću `pelican-quickstart` ima dva fajla sa podešavanjima:

- `pelicanconf.py` se koristi za lokalni razvoj i postavlja `SITEURL = ""`. Šablon tada izostavlja `url`, a vidžet koristi adresu stranice u pregledaču.
- `publishconf.py` se koristi za objavljeni sajt. Postavite `SITEURL` u ovom fajlu na adresu sajta, uključujući `https://` i bez kose crte na kraju.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` uvozi podešavanja iz `pelicanconf.py`, pa `THEME_TEMPLATES_OVERRIDES` ne treba ponavljati.

Generišite produkcijsku verziju sajta sa `publishconf.py`, a zatim primenite folder `output` svojim uobičajenim radnim tokom:

[inline-code-attrs-start title = 'Generiši produkcijski sajt'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

`urlId` članka je isti u obe verzije, pa se komentari objavljeni u lokalnom pregledu dodaju u nit objavljenog članka.