Niz komentara stranice identificiran je njegovim [urlId](/guide-customizations-and-configuration.html#url-id), koji predlošci u ovom vodiču generiraju iz putanje stranice. Promjena naslova stranice ili domene web-lokacije ne utječe na njezin niz.

Putanja se mijenja kada preimenujete ili premjestite Markdown datoteku, ili kada promijenite postavku `use_directory_urls`. Stranica tada učitava novi, prazan niz. Postojeći komentari ostaju spremljeni pod prethodnom putanjom.

Kako biste zadržali niz prilikom premještanja stranice, postavite `comments_id` u front matter premještene stranice na njezinu prethodnu putanju:

[inline-code-attrs-start title = 'Front Matter premještene stranice'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

Vrijednost mora točno odgovarati prethodnom `urlId`, uključujući početnu i završnu kosu crtu. Za stranicu generiranu iz `docs/guide/install.md`, vrijednost je `/guide/install/`. Ako je `use_directory_urls` `false`, vrijednost je `/guide/install.html`.

`comments_id` je svojstvo definirano predlošcima u ovom vodiču i nije MkDocs postavka. Dvije stranice s istim `comments_id` prikazuju isti niz.