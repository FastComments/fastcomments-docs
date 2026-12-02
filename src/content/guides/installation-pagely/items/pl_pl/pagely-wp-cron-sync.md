Wtyczka kopiuje nowe komentarze, edycje i usunięcia z FastComments do bazy danych WordPress za pomocą zdarzenia WP-Cron, `fastcomments_cron_hook`. Interwał ustawia się opcją `Sync Interval` w sekcji `Advanced Settings` na stronie wtyczki FastComments: co 24 godziny (domyślnie), co godzinę, co 15 minut lub co 5 minut. Duży początkowy import komentarzy jest również kontynuowany w tle za pomocą jednorazowych zdarzeń WP-Cron.

#### Jak Pagely uruchamia WP-Cron

Na Pagely WP-Cron nie jest uruchamiany przy ładowaniu stron. Zadania harmonogramu WordPress są uruchamiane przez cron na poziomie serwera co trzy minuty domyślnie w planach VPS, a interwał można dostosować ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). Synchronizacja FastComments uruchamia się zgodnie z harmonogramem niezależnie od tego, czy strony są serwowane z pamięci podręcznej, do około trzech minut po zaplanowanym czasie. Nie jest wymagana żadna zmiana konfiguracji.

Pulpit WordPress może wyświetlać powiadomienie, że `DISABLE_WP_CRON` jest ustawione na true i że zaplanowane zadania nie są uruchamiane. Pagely dokumentuje to powiadomienie jako oczekiwane zachowanie: zaplanowane zadania są uruchamiane przez cron serwera ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Sprawdzanie zdarzenia synchronizacji

Przez SSH można wyświetlić listę zdarzenia synchronizacji i czas jego następnego uruchomienia za pomocą WP-CLI lub uruchomić je natychmiast:

[inline-code-attrs-start title = 'Sprawdzanie zdarzenia synchronizacji FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Synchronizację można również uruchomić ze strony wtyczki FastComments za pomocą `Manually Sync`.