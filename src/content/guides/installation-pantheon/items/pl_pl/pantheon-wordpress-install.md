W Pantheon kod można dodawać lub zmieniać tylko w środowisku Dev (oraz w środowiskach Multidev). Test i Live otrzymują kod poprzez deploje, a ich kod jest tylko do odczytu. Instalacja wtyczki z panelu WordPress działa tylko na Dev w trybie połączenia SFTP. Jeśli WordPress prosi o dane FTP, środowisko lub tryb połączenia jest nieprawidłowy.

#### Instalacja na Dev

1. W Pantheon Site Dashboard otwórz zakładkę `Dev`, wybierz `Code` i ustaw tryb połączenia na `SFTP`.
2. Kliknij `Site Admin`, aby otworzyć panel WordPress środowiska Dev.
3. Przejdź do `Plugins > Add New`, wyszukaj `FastComments` i kliknij `Install Now`.
4. Wróć do Site Dashboard, przejrzyj oczekujące zmiany, wpisz komunikat commita i kliknij `Commit`.

Wtyczka jest również dostępna na [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/). Strony oparte na upstreamie Pantheon `wordpress-composer-managed` dodają wtyczki za pomocą Composera, z mirrora WordPress.org skonfigurowanego w pliku `composer.json` strony (WPackagist lub WP Packages).

#### Deploy na Test i Live

1. Otwórz zakładkę `Test`, wybierz `Deploys` i kliknij `Deploy Code from Development to Test Environment`.
2. Otwórz zakładkę `Live`, wybierz `Deploys` i kliknij `Deploy Code from Test to Live Environment`.

Aktywacja wtyczki jest zapisywana w bazie danych, a każde środowisko ma własną bazę danych. Aktywuj wtyczkę w każdym środowisku, w którym chcesz używać FastComments, z poziomu `Plugins` w panelu WordPress danego środowiska.

Te same kroki z użyciem Terminus:

[inline-code-attrs-start title = 'Instalacja i deploy z Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Uruchomienie konfiguracji na Live

Kliknij `FastComments` w lewej nawigacji WordPress na stronie Live i wykonaj kroki konfiguracji. Baza danych Live zawiera aktualne komentarze strony, więc uruchom tam konfigurację, aby przesłać je do FastComments. Konfiguracja jest opisana w [przewodniku WordPress](/guide-installation-wordpress.html).

#### Wymagania sieciowe

Wszystkie żądania wykonywane przez wtyczkę to wychodzące żądania HTTPS z Pantheon do `fastcomments.com`, lub do `eu.fastcomments.com` w przypadku kont EU. Trasy REST wtyczki pod `/wp-json/fastcomments/v1/api/` są używane przez strony administracyjne wtyczki i wymagają uprawnień administratora.