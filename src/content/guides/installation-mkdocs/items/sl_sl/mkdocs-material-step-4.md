Predloga iz 2. koraka prikaže pripomoček na straneh, kjer je lastnost `comments` nastavljena na `true`.

#### Ena stran

Dodajte `comments: true` v front matter na vrhu Markdown datoteke strani:

[inline-code-attrs-start title = 'Front Matter strani'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### Vse strani v mapi

Vtičnik meta uporabi front matter za vsako stran v mapi in njenih podmapah. Vključen je s Material for MkDocs 9.6.0 in kasnejšimi različicami. Omogočite ga v `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs omogoči vtičnik `search` privzeto le, kadar nastavitev `plugins` ni prisotna, zato naštejte `search` izrecno, da ohranite iskalno vrstico.

Ustvarite datoteko z imenom `.meta.yml` v mapi, na primer `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

Za izklop komentarjev na eni strani v mapi nastavite `comments: false` v front matter te strani.

#### Vse strani

Za prikaz komentarjev na vsaki strani brez vtičnika meta zamenjajte prvo vrstico datoteke `overrides/partials/comments.html` z naslednjim:

[inline-code-attrs-start title = 'Pogoj za vse strani'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

Strani, ki v svojem front matter nastavijo `comments: false`, ne prikažejo pripomočka. Strani s seznamom objav, ki jih ustvari vtičnik blog, uporabljajo predlogo, ki ne vključuje delne predloge za komentarje, zato se pripomoček prikaže na blog objavah in ne na seznamih.

#### Predogled spletnega mesta

Zaženite lokalni strežnik z `mkdocs serve` in odprite stran z omogočenimi komentarji. Pripomoček se prikaže pod vsebino strani.

Lokalni predogled in objavljeno spletno mesto uporabljata isti `urlId` za stran, zato so komentarji, objavljeni v predogledu, dodani v niti objavljene strani.