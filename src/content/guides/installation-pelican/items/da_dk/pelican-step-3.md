Generér webstedet og start den lokale server fra projektets rodmappe:

[inline-code-attrs-start title = 'Forhåndsvis webstedet'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

Åbn en artikel på `http://localhost:8000/`. Widgetten vises under artiklen.

Indstillingen `--autoreload` overvåger indholdet, indstillingsfilen og temaet. Den overvåger ikke mapperne i `THEME_TEMPLATES_OVERRIDES`, så genstart kommandoen efter redigering af `theme_overrides/article.html`.

#### SITEURL i udvikling og produktion

Et projekt oprettet med `pelican-quickstart` har to indstillingsfiler:

- `pelicanconf.py` bruges til lokal udvikling og sætter `SITEURL = ""`. Skabelonen udelader derefter `url`, og widgetten bruger adressen på siden i browseren.
- `publishconf.py` bruges til det publicerede websted. Sæt `SITEURL` i denne fil til webstedets adresse, inklusive `https://` og uden afsluttende skråstreg.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` importerer indstillingerne fra `pelicanconf.py`, så `THEME_TEMPLATES_OVERRIDES` behøver ikke gentages.

Generér produktionsversionen af webstedet med `publishconf.py`, og deploy derefter mappen `output` med din sædvanlige arbejdsgang:

[inline-code-attrs-start title = 'Generér produktionswebstedet'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

`urlId` for en artikel er det samme i begge versioner, så kommentarer skrevet i den lokale forhåndsvisning tilføjes til tråden for den publicerede artikel.