Na WordPress VIP nie można instalować, aktualizować ani usuwać wtyczek z panelu administracyjnego WordPress. Są one dodawane poprzez zatwierdzenie ich plików do katalogu `/plugins` repozytorium GitHub wpcomvip aplikacji ([Add a plugin](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP wymaga osobnego pull requesta dla każdej wtyczki.

Każde środowisko wdraża z jednej gałęzi repozytorium. Gałąź jest widoczna w VIP Dashboard w sekcji `Code > Repository Management` dla wybranego środowiska. W poniższych poleceniach zastąp `<repository>` nazwą repozytorium, a `<non-production-branch>` gałęzią, która wdraża do środowiska nieprodukcyjnego:

[inline-code-attrs-start title = 'Dodanie wtyczki FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

Archiwum zawiera bieżące wydanie z [wordpress.org](https://wordpress.org/plugins/fastcomments/). Rozpakowuje się do `plugins/fastcomments`, a głównym plikiem wtyczki jest `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

Otwórz pull request z gałęzi `add/fastcomments` względem gałęzi nieprodukcyjnej. Scalanie go wdraża kod do tego środowiska. Po przetestowaniu otwórz drugi pull request z gałęzi `add/fastcomments` względem gałęzi, która wdraża do środowiska produkcyjnego.

Te kroki dotyczą środowisk korzystających z Default Deployment. Środowisko korzystające z Custom Deployment wdraża kod z innego repozytorium. W takim przypadku dodaj wtyczkę do katalogu `/plugins` w tym repozytorium.

#### System plików

Kontenery aplikacji na WordPress VIP są tylko do odczytu, a wtyczki zapisujące pliki do lokalnego systemu plików nie działają bez zmian ([Plugin incompatibilities](https://docs.wpvip.com/plugins/incompatibilities/)). Wtyczka FastComments nie zapisuje plików. Przechowuje swoje ustawienia jako opcje WordPress, a stan synchronizacji w dwóch tabelach bazy danych, `fastcomments_comment_ids` i `fastcomments_event_ids`, z prefiksem tabel witryny.

#### Żądania wychodzące

Cała komunikacja między wtyczką a FastComments to wychodzące żądania HTTPS z serwera WordPress do `fastcomments.com` lub `eu.fastcomments.com` dla kont EU, za pośrednictwem WordPress HTTP API. FastComments nie otwiera połączeń przychodzących do witryny.

Wtyczka wysyła te żądania podczas konfiguracji, gdy uruchamia się synchronizacja, gdy administrator korzysta z ustawień synchronizacji i SSO wtyczki oraz, przy włączonym SSO, gdy użytkownik WordPress jest tworzony lub zmieniany. Nie wysyła żądań do FastComments podczas renderowania wpisu. Przeglądarka odwiedzającego ładuje komentarze.