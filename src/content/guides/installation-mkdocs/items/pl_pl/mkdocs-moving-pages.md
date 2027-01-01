Wątek komentarzy strony jest identyfikowany przez jego [urlId](/guide-customizations-and-configuration.html#url-id), który szablony w tym przewodniku generują ze ścieżki strony. Zmiana tytułu strony lub domeny witryny nie wpływa na jej wątek.

Ścieżka zmienia się, gdy zmienisz nazwę lub przeniesiesz plik Markdown, albo gdy zmienisz ustawienie `use_directory_urls`. Strona załaduje wtedy nowy, pusty wątek. Istniejące komentarze pozostają zapisane pod poprzednią ścieżką.

Aby zachować wątek przy przenoszeniu strony, ustaw `comments_id` w front matter przenoszonej strony na jej poprzednią ścieżkę:

[inline-code-attrs-start title = 'Front Matter przeniesionej strony'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

Wartość musi dokładnie odpowiadać poprzedniemu `urlId`, łącznie z ukośnikami na początku i na końcu. Dla strony wygenerowanej z `docs/guide/install.md` wartością jest `/guide/install/`. Jeśli `use_directory_urls` ma wartość `false`, wartością jest `/guide/install.html`.

`comments_id` to właściwość zdefiniowana przez szablony w tym przewodniku, a nie ustawienie MkDocs. Dwie strony z tym samym `comments_id` wyświetlają ten sam wątek.