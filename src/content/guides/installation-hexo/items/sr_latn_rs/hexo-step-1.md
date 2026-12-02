Hexo učitava svaki JavaScript fajl u fascikli `scripts` sajta tokom inicijalizacije.

U korenskoj fascikli vašeg Hexo sajta (fascikla koja sadrži `_config.yml`), napravite fasciklu pod nazivom `scripts` ako već ne postoji. Unutar nje napravite fajl pod nazivom `fastcomments.js`:

[inline-code-attrs-start title = 'Lokacija fajla'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Koristite fasciklu `scripts` sajta, a ne fasciklu unutar teme, kako bi fajl bio sačuvan kada se tema ažurira ili zameni.