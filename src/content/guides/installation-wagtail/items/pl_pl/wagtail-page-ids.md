Wątek komentarzy jest identyfikowany przez ID strony Wagtail, więc wątek jest powiązany z rekordem strony.

- Przeniesienie strony lub zmiana jej sluga zachowuje jej ID. Strona zachowuje swoje komentarze.
- Skopiowanie strony tworzy nową stronę z nowym ID. Kopia zaczyna z pustym wątkiem, a oryginalna strona zachowuje swoje komentarze.
- Alias strony to osobna strona z własnym ID. Ma własny wątek.

#### Strony przetłumaczone

W Wagtail każde tłumaczenie strony to osobna strona z własnym ID. Domyślnie każde tłumaczenie ma zatem własny wątek komentarzy.

Tłumaczenia tej samej strony współdzielą tę samą wartość `translation_key`, czyli UUID. Moduł `simple_translation` w Wagtail zachowuje tę wartość przy kopiowaniu strony do innego języka. Aby wyświetlić jeden wątek komentarzy na wszystkich tłumaczeniach strony, użyj klucza tłumaczenia jako `urlId` w `includes/fastcomments.html`:

[inline-code-attrs-start title = 'Jeden wątek dla wszystkich tłumaczeń'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
urlId: '{{ page.translation_key }}',
[inline-code-end]

Wagtail nadaje stronie nowy `translation_key`, gdy strona jest kopiowana w eksploratorze stron, więc kopia nadal ma własny wątek.

Wybierz tę wartość, zanim witryna będzie miała komentarze. Zmiana `urlId` na działającej witrynie powoduje, że każda strona ładuje inny wątek, a komentarze w istniejących wątkach nie są już wyświetlane.