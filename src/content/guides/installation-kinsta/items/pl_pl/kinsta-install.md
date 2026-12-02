Witryny Kinsta korzystają ze standardowego instalatora wtyczek WordPress. MyKinsta może aktualizować, aktywować i dezaktywować już zainstalowane wtyczki, ale nowe wtyczki instaluje się z poziomu WordPressa.

#### Instalacja z WordPressa

1. Zaloguj się do panelu administracyjnego WordPress witryny.
2. Przejdź do `Plugins > Add New` i wyszukaj `FastComments`.
3. Kliknij `Install Now`, a następnie `Activate`.

Wtyczkę można również pobrać z [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) i wgrać przez `Plugins > Add New > Upload Plugin`.

FastComments nie znajduje się na [liście zakazanych i niekompatybilnych wtyczek](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/) Kinsty, więc Kinsta nie blokuje jego instalacji.

#### Uruchomienie konfiguracji

Kliknij `FastComments` w lewej nawigacji WordPressa i wykonaj kroki konfiguracji. Konfiguracja tworzy lub łączy Twoje konto FastComments, pyta, czy konto jest hostowane w UE, i może przesłać istniejące komentarze WordPressa. Kroki są opisane w [przewodniku WordPress](/guide-installation-wordpress.html).

Uruchom konfigurację na środowisku produkcyjnym (live), które zawiera aktualne komentarze witryny. Zobacz `Staging Environments and Domains` przed testowaniem na środowisku staging Kinsty.

#### Wymagania sieciowe

Wszystkie żądania wykonywane przez wtyczkę to wychodzące żądania HTTPS z serwera Kinsta do `fastcomments.com` lub do `eu.fastcomments.com` w przypadku kont UE. Trasy REST wtyczki pod `/wp-json/fastcomments/v1/api/` są używane przez strony administracyjne wtyczki i wymagają uprawnień administratora. Nie są potrzebne żadne reguły zapory dla ruchu przychodzącego ani zmiany konfiguracji Kinsty.