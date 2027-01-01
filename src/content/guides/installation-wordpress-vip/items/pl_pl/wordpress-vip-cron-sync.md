Wtyczka kopiuje nowe komentarze, edycje i usunięcia z FastComments do bazy danych WordPress za pomocą zdarzenia WP-Cron, `fastcomments_cron_hook`. Kopia jest przechowywana na potrzeby kopii zapasowych oraz wtyczek, które odczytują komentarze WordPress. Komentarze są wyświetlane odwiedzającym z FastComments, więc harmonogram synchronizacji nie wpływa na to, co widzą odwiedzający.

#### Jak WordPress VIP uruchamia Cron

WordPress VIP uruchamia zdarzenia WP-Cron za pomocą wtyczki Cron Control. Runner sprawdza co 30 sekund, czy są zdarzenia do wykonania, i uruchamia je w kontenerach oddzielonych od tych, które obsługują żądania webowe. Odsłony stron nie wywołują crona, a `wp-cron.php` jest wyłączone ([WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/)).

Synchronizacja FastComments korzysta ze standardowych funkcji WP-Cron i nie wymaga konfiguracji Cron Control. Działa zgodnie z harmonogramem niezależnie od ruchu na stronie czy buforowania stron.

#### Interwał synchronizacji

Interwał ustawia się opcją `Sync Interval` w sekcji `Advanced Settings` na stronie wtyczki FastComments:

- Co 24 godziny (domyślnie)
- Co godzinę
- Co 15 minut
- Co 5 minut

Dokumentacja WordPress VIP stanowi, że zdarzenia cron uruchamiane częściej niż co 15 minut [mogą znacząco wpłynąć na wydajność strony](https://docs.wpvip.com/technical-references/code-review/vip-warnings/). Używaj interwału 15 minut lub dłuższego.

#### Początkowe przesyłanie komentarzy

Jeśli strona konfiguracji zostanie zamknięta podczas przesyłania istniejących komentarzy, przesyłanie jest kontynuowane za pomocą zdarzeń jednorazowych na hooku `fastcomments_send_comments_continue_hook`. Każde zdarzenie przesyła komentarze przez około 15 sekund i planuje następne, aż wszystkie komentarze zostaną przesłane.

#### Sprawdzanie zdarzenia synchronizacji

Za pomocą VIP-CLI możesz wyświetlić zdarzenie synchronizacji i czas jego następnego uruchomienia lub uruchomić je natychmiast:

[inline-code-attrs-start title = 'Sprawdzanie zdarzenia synchronizacji FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

W sieci multisite dodaj `--url=<site-url>`, aby wybrać stronę.

Synchronizację można również uruchomić ze strony wtyczki FastComments przyciskiem `Manually Sync`. Zdarzenie kończy się bez synchronizacji w środowisku, w którym FastComments jest wstrzymane, zgodnie z opisem w [Environments and Data Sync](#wordpress-vip-environments).