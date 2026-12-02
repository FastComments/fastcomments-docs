Hexo indlæser hver JavaScript-fil i sidens `scripts`-mappe under initialisering.

I rodmappen af dit Hexo-site (mappen, der indeholder `_config.yml`), opret en mappe med navnet `scripts`, hvis den ikke findes. Indeni opretter du en fil med navnet `fastcomments.js`:

[inline-code-attrs-start title = 'Filplacering'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Brug sidens `scripts`-mappe, ikke en mappe inde i temaet, så filen bevares, når temaet opdateres eller udskiftes.