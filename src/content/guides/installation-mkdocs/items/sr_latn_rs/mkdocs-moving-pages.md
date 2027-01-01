Nit komentara stranice identifikuje se njenim [urlId](/guide-customizations-and-configuration.html#url-id), koji šabloni u ovom vodiču generišu iz putanje stranice. Promena naslova stranice ili domena sajta ne utiče na njenu nit.

Putanja se menja kada preimenujete ili premestite Markdown fajl, ili kada promenite podešavanje `use_directory_urls`. Stranica tada učitava novu, praznu nit. Postojeći komentari ostaju sačuvani pod prethodnom putanjom.

Da biste zadržali nit prilikom premeštanja stranice, postavite `comments_id` u front matter-u premeštene stranice na njenu prethodnu putanju:

[inline-code-attrs-start title = 'Front Matter premeštene stranice'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

Vrednost mora tačno odgovarati prethodnom `urlId`, uključujući početnu i završnu kosu crtu. Za stranicu generisanu iz `docs/guide/install.md`, vrednost je `/guide/install/`. Ako je `use_directory_urls` `false`, vrednost je `/guide/install.html`.

`comments_id` je svojstvo definisano šablonima u ovom vodiču i nije MkDocs podešavanje. Dve stranice sa istim `comments_id` prikazuju istu nit.