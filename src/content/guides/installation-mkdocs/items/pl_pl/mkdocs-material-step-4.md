Szablon z kroku 2 pokazuje widżet na stronach, gdzie właściwość `comments` ma wartość `true`.

#### Pojedyncza strona

Dodaj `comments: true` do front matter na górze pliku Markdown strony:

[inline-code-attrs-start title = 'Front Matter strony'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### Wszystkie strony w folderze

Wtyczka meta stosuje front matter do każdej strony w folderze i jego podfolderach. Jest dołączona do Material for MkDocs 9.6.0 i nowszych wersji. Włącz ją w `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs włącza wtyczkę `search` domyślnie tylko wtedy, gdy ustawienie `plugins` jest nieobecne, więc wymień `search` jawnie, aby zachować pasek wyszukiwania.

Utwórz plik o nazwie `.meta.yml` w folderze, na przykład `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

Aby wyłączyć komentarze dla jednej strony w folderze, ustaw `comments: false` w front matter tej strony.

#### Wszystkie strony

Aby pokazać komentarze na każdej stronie bez wtyczki meta, zamień pierwszą linię pliku `overrides/partials/comments.html` na następującą:

[inline-code-attrs-start title = 'Warunek dla wszystkich stron'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

Strony, które ustawiają `comments: false` w swoim front matter, nie pokazują widżetu. Strony z listą wpisów generowane przez wtyczkę bloga używają szablonu, który nie zawiera partial komentarzy, więc widżet pojawia się na wpisach bloga, a nie na listach.

#### Podgląd witryny

Uruchom lokalny serwer za pomocą `mkdocs serve` i otwórz stronę, która ma włączone komentarze. Widżet pojawia się poniżej treści strony.

Lokalny podgląd i opublikowana witryna używają tego samego `urlId` dla strony, więc komentarze dodane w podglądzie są dodawane do wątku opublikowanej strony.