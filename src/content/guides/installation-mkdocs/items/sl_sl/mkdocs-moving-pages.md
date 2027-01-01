Nit komentarjev strani je določena z njenim [urlId](/guide-customizations-and-configuration.html#url-id), ki ga predloge v tem vodniku ustvarijo iz poti strani. Sprememba naslova strani ali domene spletnega mesta ne vpliva na njeno nit.

Pot se spremeni, ko preimenujete ali premaknete Markdown datoteko, ali ko spremenite nastavitev `use_directory_urls`. Stran nato naloži novo, prazno nit. Obstoječi komentarji ostanejo shranjeni pod prejšnjo potjo.

Da ohranite nit pri premikanju strani, nastavite `comments_id` v front matter premaknjene strani na njeno prejšnjo pot:

[inline-code-attrs-start title = 'Front Matter premaknjene strani'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

Vrednost se mora točno ujemati s prejšnjim `urlId`, vključno z začetnimi in končnimi poševnicami. Za stran, ustvarjeno iz `docs/guide/install.md`, je vrednost `/guide/install/`. Če je `use_directory_urls` nastavljen na `false`, je vrednost `/guide/install.html`.

`comments_id` je lastnost, definirana s strani predlog v tem vodniku, in ni nastavitev MkDocs. Dve strani z istim `comments_id` prikazujeta isto nit.