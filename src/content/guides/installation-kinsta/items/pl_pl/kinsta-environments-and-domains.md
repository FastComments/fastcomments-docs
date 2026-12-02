#### Domeny Kinsta

FastComments ładuje się tylko na domenach wymienionych na [stronie konfiguracji domen](https://fastcomments.com/auth/my-account/configure-domains) Twojego konta. Dodaj każdą domenę, z której serwowana jest witryna:

- Domena niestandardowa witryny, na przykład `example.com`.
- Domena tymczasowa, `sitename.kinsta.cloud`, jeśli korzystają z niej odwiedzający lub testerzy. Jest wymieniona w MyKinsta na stronie `Domains` witryny.
- Domeny środowisk stagingowych, jeśli testujesz FastComments na stagingu. Standardowe środowiska stagingowe używają `stg-sitename-environmentname.kinsta.cloud`, a premium środowiska stagingowe używają `env-sitename-environmentname.kinsta.cloud`. Starsze środowiska stagingowe mogą używać `staging-sitename.kinsta.cloud`.

#### Środowiska Stagingowe

Środowisko stagingowe Kinsta to kopia witryny produkcyjnej. Pełny cache stron Kinsta jest domyślnie wyłączony na stagingu, a zadania cron serwera środowiska produkcyjnego nie są aktywne na stagingu ([Dokumentacja Kinsta: Środowiska Stagingowe](https://kinsta.com/docs/wordpress-hosting/staging-environment/)).

Gdy środowisko stagingowe jest tworzone z witryny produkcyjnej, na której już działa FastComments, skopiowana baza danych zawiera ustawienia wtyczki oraz token łączący ją z Twoim kontem FastComments.

Wtyczka identyfikuje wątek komentarzy wpisu po jego identyfikatorze wpisu, a nie po domenie. Wpis na stagingowej kopii witryny pokazuje ten sam wątek komentarzy co wpis na produkcji, a komentarze dodane na stagingu pojawiają się na produkcji. Usuwaj komentarze testowe w panelu moderacji FastComments.

Skopiowany token pozwala witrynie stagingowej prowadzić własną synchronizację komentarzy z tym samym kontem. Dezaktywuj wtyczkę na stagingu, gdy nie jest testowana. Dezaktywacja usuwa token z bazy danych stagingowej i zatrzymuje tam synchronizację. Nie zmienia to witryny produkcyjnej.

#### Przenoszenie ze Stagingu na Produkcję

Kinsta może przenieść pliki, bazę danych lub oba elementy ze stagingu na produkcję. Przeniesienie bazy danych zastępuje bazę produkcyjną, a komentarze i inne zmiany dokonane na witrynie produkcyjnej od momentu utworzenia środowiska stagingowego zostaną utracone.

Aby przenieść wtyczkę FastComments ze stagingu na produkcję, przenieś tylko `Files`, a następnie aktywuj wtyczkę i uruchom konfigurację FastComments na witrynie produkcyjnej. Uruchomienie konfiguracji na produkcji przesyła aktualne komentarze witryny produkcyjnej.