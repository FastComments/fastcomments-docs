Hexo tijekom inicijalizacije učitava svaku JavaScript datoteku u mapi `scripts` stranice.

U korijenskoj mapi vaše Hexo stranice (mapa koja sadrži `_config.yml`), stvorite mapu pod nazivom `scripts` ako ne postoji. Unutar nje stvorite datoteku pod nazivom `fastcomments.js`:

[inline-code-attrs-start title = 'Lokacija datoteke'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Koristite mapu `scripts` stranice, a ne mapu unutar teme, kako bi datoteka bila sačuvana kada se tema ažurira ili zamijeni.