Predložak iz koraka 2 prikazuje widget na stranicama gdje je svojstvo `comments` postavljeno na `true`.

#### Jedna stranica

Dodajte `comments: true` u front matter na vrhu Markdown datoteke stranice:

[inline-code-attrs-start title = 'Front matter stranice'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Naslov stranice
[inline-code-end]

#### Sve stranice u mapi

Meta plugin primjenjuje front matter na svaku stranicu u mapi i njezinim podmapama. Uključen je u Material for MkDocs 9.6.0 i novijim verzijama. Omogućite ga u `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs omogućuje plugin `search` prema zadanim postavkama samo kada postavka `plugins` nije prisutna, pa izričito navedite `search` kako biste zadržali traku za pretraživanje.

Stvorite datoteku pod nazivom `.meta.yml` u mapi, na primjer `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

Da biste isključili komentare za jednu stranicu u mapi, postavite `comments: false` u front matteru te stranice.

#### Sve stranice

Da biste prikazali komentare na svakoj stranici bez meta plugina, zamijenite prvi redak datoteke `overrides/partials/comments.html` sljedećim:

[inline-code-attrs-start title = 'Uvjet za sve stranice'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

Stranice koje postave `comments: false` u svom front matteru ne prikazuju widget. Stranice s popisom objava koje generira blog plugin koriste predložak koji ne uključuje comments partial, pa se widget prikazuje na blog objavama, a ne na popisima.

#### Pretpregled stranice

Pokrenite lokalni poslužitelj s `mkdocs serve` i otvorite stranicu koja ima omogućene komentare. Widget se pojavljuje ispod sadržaja stranice.

Lokalni pretpregled i objavljena stranica koriste isti `urlId` za stranicu, pa se komentari objavljeni u pretpregledu dodaju u nit objavljene stranice.