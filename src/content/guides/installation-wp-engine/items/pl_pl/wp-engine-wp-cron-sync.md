Wtyczka kopiuje nowe komentarze, edycje i usunięcia z FastComments do bazy danych WordPress za pomocą zdarzenia WP-Cron, `fastcomments_cron_hook`. Interwał ustawia się opcją `Sync Interval` w sekcji `Advanced Settings` na stronie wtyczki FastComments: co 24 godziny (domyślnie), co godzinę, co 15 minut lub co 5 minut. Duży początkowy import komentarzy jest również kontynuowany w tle za pomocą jednorazowych zdarzeń WP-Cron.

#### Domyślne zachowanie WP-Cron

Domyślnie WP-Cron sprawdza zaległe zdarzenia przy ładowaniu strony, więc zdarzenia są wykonywane tylko wtedy, gdy witryna otrzymuje ruch. WP Engine dokumentuje niski ruch jako najczęstszą przyczynę opóźnienia zdarzenia względem zaplanowanego czasu ([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/)). Odsłony stron serwowane z pamięci podręcznej nie są przetwarzane przez PHP i nie uruchamiają WP-Cron, więc na witrynie, w której większość anonimowego ruchu jest buforowana, synchronizacja FastComments może odbyć się później niż wybrany interwał.

#### Włączanie Alternate Cron

Alternate Cron w WP Engine to usługa na serwerze, która co minutę odpytuje `wp-cron.php` i uruchamia zaległe zdarzenia. Włącz ją dla każdego środowiska, w którym aktywna jest wtyczka:

1. W WP Engine User Portal przejdź do strony `Sites` i wybierz środowisko.
2. Kliknij `Utilities` w menu po lewej stronie. Może być konieczne rozwinięcie listy `Advanced`.
3. Włącz przełącznik `Alternate cron`.

Alternate Cron ustawia `define( 'DISABLE_WP_CRON', true );` w pliku `wp-config.php` środowiska. Ręczne dodanie tej linii nie włącza Alternate Cron.

Alternate Cron działa z ochroną hasłem WP Engine. Nie działa w środowiskach chronionych innymi metodami, takimi jak uwierzytelnianie podstawowe, ponieważ `wp-cron.php` musi pozostać publicznie dostępny. WP-Cron również nie działa na witrynach za uwierzytelnianiem podstawowym.

#### Sprawdzanie zdarzenia synchronizacji

Przez SSH wyświetl zdarzenie synchronizacji i czas jego następnego uruchomienia za pomocą WP-CLI lub uruchom je natychmiast:

[inline-code-attrs-start title = 'Sprawdzanie zdarzenia synchronizacji FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Synchronizację można również uruchomić ze strony wtyczki FastComments opcją `Manually Sync`.