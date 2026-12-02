Wtyczka kopiuje komentarze z FastComments z powrotem do bazy danych WordPress za pomocą zdarzenia WP-Cron, `fastcomments_cron_hook`. Kopia jest przechowywana na potrzeby kopii zapasowych oraz wtyczek, które odczytują komentarze WordPress. Komentarze są wyświetlane odwiedzającym z FastComments, więc harmonogram synchronizacji nie wpływa na to, co widzą odwiedzający.

#### Interwał synchronizacji

Wybierz częstotliwość uruchamiania synchronizacji za pomocą ustawienia `Sync Interval` na stronie `Advanced Settings` wtyczki:

- Co 24 godziny (domyślnie)
- Co godzinę
- Co 15 minut
- Co 5 minut

#### Jak Kinsta uruchamia WP-Cron

Kinsta uruchamia zadanie cron na serwerze na każdej stronie, która uruchamia WP-Cron co 15 minut ([Kinsta: How to Disable WP-Cron](https://kinsta.com/blog/disable-wp-cron/)). WordPress uruchamia również WP-Cron podczas żądań stron docierających do WordPress, chyba że `DISABLE_WP_CRON` jest ustawione na `true` w `wp-config.php`. Strony serwowane z pamięci podręcznej stron Kinsta nie docierają do WordPress.

Dzięki cronowi serwerowemu interwały dzienne, godzinne i 15-minutowe działają zgodnie z harmonogramem bez dodatkowej konfiguracji. Interwał 5-minutowy działa tylko tak często, jak WP-Cron. Wsparcie Kinsta może skrócić interwał crona serwerowego dla danej strony, a minimalny interwał, jaki Kinsta dopuszcza dla zadań cron serwerowych, wynosi 5 minut ([Kinsta Docs: Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/)).

#### Wstępne przesyłanie komentarzy

Podczas konfiguracji wtyczka przesyła istniejące komentarze WordPress do FastComments, dopóki strona konfiguracji jest otwarta. Jeśli strona konfiguracji zostanie zamknięta przed zakończeniem przesyłania, przesyłanie kontynuuje za pomocą jednorazowych zdarzeń WP-Cron, więc posuwa się za każdym razem, gdy uruchamia się WP-Cron: co 15 minut dzięki cronowi serwerowemu Kinsta lub wcześniej przy żądaniach docierających do WordPress. Pozostaw stronę konfiguracji otwartą do czasu zakończenia przesyłania.

#### Ręczne uruchamianie synchronizacji

Synchronizację można uruchomić w dowolnym momencie z panelu wtyczki za pomocą `Manually Sync`, jak opisano w [przewodniku WordPress](/guide-installation-wordpress.html). Przez SSH WP-CLI może uruchomić zdarzenie bezpośrednio:

[inline-code-attrs-start title = 'Uruchom synchronizację FastComments za pomocą WP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]