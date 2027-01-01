Ti koraki veljajo za Softr Classic aplikacije.

1. Odprite aplikacijo v Softr Studio in pojdite na stran, ki naj ima komentarje.
2. Dodajte blok in izberite `Static`, nato `Custom code`.
3. Odprite nastavitve bloka in prilepite naslednjo kodo:

[code-example-start config = {}; title = 'FastComments koda za Softr'; code-example-end]

Če ste prijavljeni v FastComments, zgornji izrezek vsebuje vaš tenant ID. Če je tenant ID v izrezku `demo`, se prijavite in ponovno naložite to stran, ali pa zamenjajte `demo` z vašim tenant ID.

Kliknite `Preview` za preverjanje strani, nato pa objavite aplikacijo.

Vtičnik identificira nit komentarjev po URL-ju strani, zato lahko isto kodo dodate na več statičnih strani in vsaka stran ima svojo nit. Za stran, ki vsebuje blok Item Details, uporabite namesto tega [kodo za item details](#softr-item-details).