Moduł FastComments jest opublikowany na [drupal.org/project/fcom](https://www.drupal.org/project/fcom). Obsługuje Drupal 10 i 11 oraz wymaga PHP 8.1 lub nowszego. Pakiet Composer to `drupal/fcom`, a nazwa maszynowa modułu to `fastcomments`. Zależy wyłącznie od modułów rdzenia `user` i `field`.

#### Dodanie modułu za pomocą Integrated Composer

Strony Drupal na upstreamie `drupal-composer-managed` w Pantheon używają Integrated Composer. Pantheon uruchamia `composer install` przy wypchnięciu kodu, korzystając z zatwierdzonego pliku `composer.lock`, więc zatwierdzane są tylko `composer.json` i `composer.lock`. Instalowanie modułów z interfejsu administracyjnego Drupal nie aktualizuje `composer.json`, a moduły dodane w ten sposób są usuwane podczas kolejnego builda.

1. W Pantheon Site Dashboard otwórz zakładkę `Dev`, wybierz `Code` i ustaw tryb połączenia na `Git`.
2. Kliknij `Clone with Git` i uruchom polecenie klonowania w terminalu.
3. W sklonowanym repozytorium dodaj moduł i wypchnij zmianę:

[inline-code-attrs-start title = 'Dodanie modułu FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

Środowisko Dev śledzi gałąź `master`. Pantheon uruchamia Composer i wdraża zmianę do Dev.

#### Włączenie i konfiguracja na Dev

Włącz moduł za pomocą Terminus lub z poziomu `Extend` (`/admin/modules`) na stronie Dev:

[inline-code-attrs-start title = 'Włączenie modułu na Dev'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Skonfiguruj Tenant ID, API Secret i tryb SSO w `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`) oraz dodaj pole `FastComments` do typów zawartości. Te kroki oraz opcje przechowywania API Secret poza bazą danych są opisane w [przewodniku Drupal](/guide-installation-drupal.html).

#### Wdrożenie na Test i Live

1. Otwórz zakładkę `Test`, wybierz `Deploys` i kliknij `Deploy Code from Development to Test Environment`.
2. Otwórz zakładkę `Live`, wybierz `Deploys` i kliknij `Deploy Code from Test to Live Environment`.

Wdrożenie przenosi tylko kod. Status modułu i konfiguracja modułu są przechowywane w bazie danych każdego środowiska. Włącz i skonfiguruj moduł na Test i Live lub wdróż konfigurację za pomocą swojego przepływu zarządzania konfiguracją:

[inline-code-attrs-start title = 'Włączenie modułu na Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

Moduł nie korzysta z crona Drupal, więc godzinowy cron w Pantheon na niego nie wpływa. Widżet ładuje komentarze z FastComments w przeglądarce podczas wyświetlania strony.

#### URL webhooka

Strona ustawień modułu pokazuje URL webhooka (`/fastcomments/webhook`) do skonfigurowania na [stronie webhooków FastComments](https://fastcomments.com/auth/my-account/manage-data/webhooks) dla e-maili powiadamiających o komentarzach. URL jest budowany na podstawie domeny środowiska, na którym otwarto stronę ustawień. Otwórz stronę ustawień na Live z niestandardową domeną witryny, aby webhook wskazywał na Live, a nie na domenę `pantheonsite.io`.