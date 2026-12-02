Wtyczka kopiuje komentarze z FastComments z powrotem do bazy danych WordPress za pomocą zdarzenia WP-Cron, `fastcomments_cron_hook`. Kopia jest przechowywana na potrzeby kopii zapasowych oraz wtyczek, które odczytują komentarze WordPress. Komentarze są wyświetlane odwiedzającym z FastComments, więc harmonogram synchronizacji nie wpływa na to, co widzą odwiedzający.

#### Interwał synchronizacji

Wybierz, jak często synchronizacja ma być uruchamiana, za pomocą ustawienia `Sync Interval` na stronie `Advanced Settings` wtyczki:

- Co 24 godziny (domyślnie)
- Co godzinę
- Co 15 minut
- Co 5 minut

#### Jak Pantheon uruchamia WP-Cron

Nadrzędne repozytorium WordPress Pantheon wyłącza WP-Cron przy żądaniach stron. Zamiast tego Pantheon Cron uruchamia `wp cron event run --due-now` raz na godzinę w każdym środowisku. Nie jest on uruchamiany w środowiskach bezczynnych, które zostały wyłączone, a pojedyncze uruchomienie crona może trwać maksymalnie 180 sekund ([Dokumentacja Pantheon: Cron dla WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

Interwały `Every 24 hours` i `Every hour` są uruchamiane zgodnie z harmonogramem dzięki Pantheon Cron. Interwały `Every 15 minutes` i `Every 5 minutes` są uruchamiane co najwyżej raz na godzinę, chyba że zewnętrzna usługa wywołuje cron witryny. Aby uruchamiać cron częściej, dokumentacja Pantheon opisuje wyłączenie WP-Cron w `wp-config.php` powyżej `require_once` dla `wp-config-pantheon.php` oraz wywoływanie `https://example.com/wp-cron.php?doing_wp_cron` z zewnętrznej usługi cron, na przykład co 15 minut.

W WordPress Multisite Pantheon Cron jest domyślnie wyłączony, a standardowy WP-Cron działa przy żądaniach stron.

#### Początkowe przesyłanie komentarzy

Podczas konfiguracji wtyczka przesyła istniejące komentarze WordPress do FastComments, dopóki strona konfiguracji jest otwarta. Jeśli strona konfiguracji zostanie zamknięta przed zakończeniem przesyłania, przesyłanie jest kontynuowane za pomocą jednorazowych zdarzeń WP-Cron, które w Pantheon są uruchamiane przez Pantheon Cron raz na godzinę. Pozostaw stronę konfiguracji otwartą do zakończenia przesyłania.

#### Ręczne uruchamianie synchronizacji

Synchronizację można uruchomić w dowolnym momencie z panelu wtyczki za pomocą opcji `Manually Sync`, jak opisano w [przewodniku WordPress](/guide-installation-wordpress.html). Za pomocą Terminus można uruchomić zaległe zdarzenia WP-Cron środowiska:

[inline-code-attrs-start title = 'Uruchamianie zaległych zdarzeń cron za pomocą Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]