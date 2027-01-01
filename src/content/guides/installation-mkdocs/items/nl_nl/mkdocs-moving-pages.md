De commentaardraad van een pagina wordt geïdentificeerd door zijn [urlId](/guide-customizations-and-configuration.html#url-id), die de templates in deze guide genereren op basis van het pad van de pagina. Het wijzigen van de titel van een pagina of het domein van de site heeft geen invloed op de draad.

Het pad verandert wanneer je het Markdown-bestand hernoemt of verplaatst, of wanneer je de instelling `use_directory_urls` wijzigt. De pagina laadt dan een nieuwe, lege draad. De bestaande reacties blijven bewaard onder het vorige pad.

Om de draad te behouden bij het verplaatsen van een pagina, stel je `comments_id` in de front matter van de verplaatste pagina in op het vorige pad:

[inline-code-attrs-start title = 'Front Matter van een Verplaatste Pagina'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

De waarde moet exact overeenkomen met de vorige `urlId`, inclusief de voorloop- en volgslashes. Voor een pagina die is gegenereerd vanuit `docs/guide/install.md` is de waarde `/guide/install/`. Als `use_directory_urls` `false` is, is de waarde `/guide/install.html`.

`comments_id` is een eigenschap die is gedefinieerd door de templates in deze guide en is geen MkDocs-instelling. Twee pagina's met dezelfde `comments_id` tonen dezelfde draad.