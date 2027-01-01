Genereer de site en start de lokale server vanuit de hoofdmap van het project:

[inline-code-attrs-start title = 'Bekijk de Site'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

Open een artikel op `http://localhost:8000/`. De widget verschijnt onder het artikel.

De optie `--autoreload` bewaakt de content, het instellingenbestand en het thema. Het bewaakt niet de mappen in `THEME_TEMPLATES_OVERRIDES`, dus herstart het commando na het bewerken van `theme_overrides/article.html`.

#### SITEURL in Development en Productie

Een project dat is aangemaakt met `pelican-quickstart` heeft twee instellingenbestanden:

- `pelicanconf.py` wordt gebruikt voor lokale ontwikkeling en stelt `SITEURL = ""` in. De template laat dan `url` weg, en de widget gebruikt het adres van de pagina in de browser.
- `publishconf.py` wordt gebruikt voor de gepubliceerde site. Stel `SITEURL` in dit bestand in op het adres van de site, inclusief `https://` en zonder slash aan het einde.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` importeert de instellingen uit `pelicanconf.py`, dus `THEME_TEMPLATES_OVERRIDES` hoeft niet herhaald te worden.

Genereer de productieversie van de site met `publishconf.py` en deploy daarna de map `output` met je gebruikelijke workflow:

[inline-code-attrs-start title = 'Genereer de Productiesite'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

De `urlId` van een artikel is in beide versies hetzelfde, dus reacties die in de lokale preview worden geplaatst, worden toegevoegd aan de thread van het gepubliceerde artikel.