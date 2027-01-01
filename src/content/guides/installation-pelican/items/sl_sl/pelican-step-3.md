Ustvarite spletno stran in zaženite lokalni strežnik iz korenske mape projekta:

[inline-code-attrs-start title = 'Predogled spletnega mesta'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

Odprite članek na `http://localhost:8000/`. Pripomoček (widget) se prikaže pod člankom.

Možnost `--autoreload` spremlja vsebino, datoteko z nastavitvami in temo. Ne spremlja map v `THEME_TEMPLATES_OVERRIDES`, zato po urejanju `theme_overrides/article.html` znova zaženite ukaz.

#### SITEURL v razvoju in produkciji

Projekt, ustvarjen z `pelican-quickstart`, ima dve datoteki z nastavitvami:

- `pelicanconf.py` se uporablja za lokalni razvoj in nastavi `SITEURL = ""`. Predloga nato izpusti `url`, pripomoček pa uporabi naslov strani v brskalniku.
- `publishconf.py` se uporablja za objavljeno spletno stran. V tej datoteki nastavite `SITEURL` na naslov spletnega mesta, vključno s `https://` in brez poševnice na koncu.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` uvozi nastavitve iz `pelicanconf.py`, zato `THEME_TEMPLATES_OVERRIDES` ni treba ponoviti.

Ustvarite produkcijsko različico spletnega mesta z `publishconf.py`, nato pa mapo `output` namestite s svojim običajnim delovnim postopkom:

[inline-code-attrs-start title = 'Ustvari produkcijsko spletno mesto'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

`urlId` članka je enak v obeh različicah, zato so komentarji, objavljeni v lokalnem predogledu, dodani v niti objavljenega članka.