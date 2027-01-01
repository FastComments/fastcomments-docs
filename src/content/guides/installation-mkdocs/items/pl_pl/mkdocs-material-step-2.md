Material for MkDocs zawiera szablon `partials/comments.html` na końcu treści strony. Wersja tego pliku dostarczona z motywem jest pusta.

Skopiuj poniższy kod do `overrides/partials/comments.html`:

[inline-code-attrs-start title = 'overrides/partials/comments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments %}
  <h2 id="__comments">{{ lang.t("meta.comments") }}</h2>
  <div
    id="fastcomments-widget"
    data-page='{{ {
      "urlId": page.meta.comments_id or "/" ~ page.url,
      "url": page.canonical_url,
      "pageTitle": page.title | striptags
    } | tojson }}'
  ></div>
{% endif %}
[inline-code-end]

Szablon generuje nagłówek, tłumaczony przez motyw na język witryny, oraz pusty kontener. Atrybut `data-page` kontenera zawiera wartości dla bieżącej strony:

- `urlId` identyfikuje wątek komentarzy strony. Jest to ścieżka strony w obrębie witryny, na przykład `/guide/install/`, lub `/` dla strony głównej. Strona może ustawić inną wartość za pomocą `comments_id`, jak opisano w [Przenoszeniu lub zmienianiu nazw stron](#mkdocs-moving-pages).
- `url` to pełny adres URL strony, generowany na podstawie `site_url`.
- `pageTitle` to tytuł wyświetlany dla strony w narzędziach moderacji.

Filtr `tojson` escapuje wartości, więc cudzysłowy w tytule nie zepsują znaczników. Zachowaj pojedyncze cudzysłowy wokół wartości `data-page`, ponieważ JSON zawiera podwójne cudzysłowy.

`page.url` nie zawiera ścieżki ustawionej w `site_url`. Jeśli publikujesz kilka kopii dokumentacji z tym samym kontem FastComments, na przykład jeden folder na wersję, strony o tej samej ścieżce współdzielą wątek. Aby je rozdzielić, dodaj prefiks do wartości, na przykład `"/v2/" ~ page.url`.