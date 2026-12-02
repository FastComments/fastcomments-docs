Skripti se naložijo ob zagonu Hexo. Če `hexo server` že teče, ga ustavite in znova zaženite, da se naloži `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Zagon lokalnega strežnika'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

Odprite objavo na `http://localhost:4000/` in preverite, ali se pripomoček za komentarje prikaže pod vsebino objave.

Ko se pripomoček prikaže pričakovano, ustvarite in namestite spletno mesto s svojim običajnim delovnim tokom, na primer:

[inline-code-attrs-start title = 'Ustvarjanje in namestitev'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` odstrani predpomnilsko datoteko in prej ustvarjene datoteke, zato se vse objave znova ustvarijo z novim skriptom.