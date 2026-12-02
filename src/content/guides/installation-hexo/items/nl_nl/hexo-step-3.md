Scripts worden geladen wanneer Hexo start. Als `hexo server` al draait, stop het en start het opnieuw zodat het `scripts/fastcomments.js` laadt:

[inline-code-attrs-start title = 'Start de lokale server'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

Open een post op `http://localhost:4000/` om te controleren dat de comment-widget onder de post-inhoud verschijnt.

Wanneer de widget zoals verwacht verschijnt, genereer en deploy de site met je gebruikelijke workflow, bijvoorbeeld:

[inline-code-attrs-start title = 'Genereren en deployen'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` verwijdert het cachebestand en de eerder gegenereerde bestanden, zodat alle posts opnieuw worden gegenereerd met het nieuwe script.