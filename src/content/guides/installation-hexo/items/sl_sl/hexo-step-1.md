Hexo med inicializacijo naloži vsako datoteko JavaScript v mapi `scripts` spletnega mesta.

V korenski mapi vašega Hexo spletnega mesta (mapa, ki vsebuje `_config.yml`) ustvarite mapo z imenom `scripts`, če ta ne obstaja. Znotraj nje ustvarite datoteko z imenom `fastcomments.js`:

[inline-code-attrs-start title = 'Lokacija datoteke'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Uporabite mapo `scripts` spletnega mesta, ne mape znotraj teme, tako da bo datoteka ohranjena, ko se tema posodobi ali zamenja.