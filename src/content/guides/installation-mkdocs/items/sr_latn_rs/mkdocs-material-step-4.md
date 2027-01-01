Šablon iz Koraka 2 prikazuje vidžet na stranicama gde je svojstvo `comments` postavljeno na `true`.

#### Jedna stranica

Dodajte `comments: true` u front matter na vrhu Markdown fajla stranice:

[inline-code-attrs-start title = 'Front Matter stranice'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### Sve stranice u fascikli

Meta plugin primenjuje front matter na svaku stranicu u fascikli i njenim podfasciklama. Uključen je u Material for MkDocs 9.6.0 i novijim verzijama. Omogućite ga u `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs omogućava plugin `search` podrazumevano samo kada podešavanje `plugins` ne postoji, pa navedite `search` eksplicitno da biste zadržali polje za pretragu.

Kreirajte fajl pod nazivom `.meta.yml` u fascikli, na primer `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

Da biste isključili komentare za jednu stranicu u fascikli, postavite `comments: false` u front matter te stranice.

#### Sve stranice

Da biste prikazali komentare na svakoj stranici bez meta plugina, zamenite prvu liniju fajla `overrides/partials/comments.html` sledećim:

[inline-code-attrs-start title = 'Uslov za sve stranice'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

Stranice koje postave `comments: false` u svom front matter ne prikazuju vidžet. Stranice sa listom objava koje generiše blog plugin koriste šablon koji ne uključuje comments partial, tako da se vidžet pojavljuje na blog objavama, a ne na listama.

#### Pregled sajta

Pokrenite lokalni server komandom `mkdocs serve` i otvorite stranicu na kojoj su komentari omogućeni. Vidžet se pojavljuje ispod sadržaja stranice.

Lokalni pregled i objavljeni sajt koriste isti `urlId` za stranicu, tako da se komentari objavljeni u pregledu dodaju u nit objavljene stranice.