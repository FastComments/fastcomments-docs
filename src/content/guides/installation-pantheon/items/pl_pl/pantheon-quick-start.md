Kod jest dodawany w środowisku Dev i wdrażany do Test oraz Live. Każde środowisko ma własną bazę danych, więc wtyczka lub moduł jest aktywowany i konfigurowany na każdym środowisku.

#### WordPress

1. Ustaw środowisko Dev w trybie połączenia SFTP, zainstaluj wtyczkę FastComments z `Plugins > Add New` w panelu WordPress witryny Dev i zatwierdź zmianę w Pantheon Site Dashboard.
2. Wdróż kod do Test i Live oraz aktywuj wtyczkę na Live.
3. Uruchom konfigurację FastComments na Live.
4. Opcjonalnie wybierz `Every hour` jako `Sync Interval` w `Advanced Settings` wtyczki. Pantheon Cron uruchamia WP-Cron raz na godzinę.

#### Drupal

1. W lokalnym klonie repozytorium witryny uruchom `composer require drupal/fcom`, zatwierdź `composer.json` i `composer.lock`, a następnie wypchnij do Dev.
2. Włącz moduł poleceniem `terminus drush <site>.dev -- en fastcomments -y` i skonfiguruj go pod adresem `/admin/config/content/fastcomments`.
3. Wdróż kod do Test i Live, a następnie włącz i skonfiguruj moduł w każdym środowisku.

#### Oba

Dodaj domenę niestandardową witryny oraz domeny `pantheonsite.io`, których używasz, na [stronie konfiguracji domen](https://fastcomments.com/auth/my-account/configure-domains). Żadne ustawienia Global CDN nie wymagają zmian.