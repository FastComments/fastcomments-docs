Hexo laadt tijdens de initialisatie elk JavaScript-bestand in de map `scripts` van de site.

Maak in de hoofdmap van je Hexo-site (de map die `_config.yml` bevat) een map genaamd `scripts` als deze nog niet bestaat. Maak daarin een bestand genaamd `fastcomments.js`:

[inline-code-attrs-start title = 'Bestandslocatie'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Gebruik de map `scripts` van de site, niet een map binnen het thema, zodat het bestand bewaard blijft wanneer het thema wordt bijgewerkt of vervangen.