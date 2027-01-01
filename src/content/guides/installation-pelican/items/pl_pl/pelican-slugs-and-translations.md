Szablon używa sluga artykułu jako [urlId](/guide-customizations-and-configuration.html#url-id) wątku komentarzy. Wątek pozostaje przypisany do artykułu, gdy zmieni się jego data lub kategoria, albo gdy zmienisz ustawienie `ARTICLE_URL`.

#### Zmiana sluga

Domyślnie Pelican generuje slug z tytułu, gdy artykuł go nie ustawia. Zmiana tytułu powoduje wtedy zmianę sluga, a artykuł wczytuje nowy, pusty wątek. Ustaw pole `Slug` w metadanych artykułu, aby slug pozostał stały:

[inline-code-attrs-start title = 'Artykuł ze stałym slugiem'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

Komentarze opublikowane pod poprzednim slugiem pozostają zapisane pod tym slugiem.

#### Artykuły przetłumaczone

Pelican traktuje artykuły o tym samym slugu i różnych wartościach `lang` jako tłumaczenia tego samego artykułu. Ponieważ tłumaczenia współdzielą slug, wszystkie wersje językowe artykułu wyświetlają ten sam wątek komentarzy.

Aby każdy język miał własny wątek, zastąp linię `urlId` w pliku `theme_overrides/article.html` następującym kodem:

[inline-code-attrs-start title = 'Jeden wątek na język'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

Podjęj tę decyzję, zanim witryna zacznie otrzymywać komentarze. Późniejsza zmiana formatu `urlId` odłączy artykuły od ich istniejących wątków.

Jeśli ustawisz `ARTICLE_TRANSLATION_ID` na pole inne niż `slug`, tłumaczenia mogą mieć różne slugi, a każdy slug ma własny wątek.