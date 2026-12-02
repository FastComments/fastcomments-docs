#### Domeny platformy

Każde środowisko Pantheon jest serwowane na domenie platformy:

- Dev: `dev-<site>.pantheonsite.io`
- Test: `test-<site>.pantheonsite.io`
- Live: `live-<site>.pantheonsite.io`
- Multidev: `<env>-<site>.pantheonsite.io`

FastComments ładuje się tylko na domenach wymienionych na [stronie konfiguracji domen](https://fastcomments.com/auth/my-account/configure-domains) Twojego konta. Dodaj domenę niestandardową witryny Live oraz każdą domenę platformy, na której przeglądasz witrynę z włączonym FastComments.

#### Kod i treść między środowiskami

Kod przenosi się w górę z Dev do Test do Live poprzez wdrożenia. Treść przenosi się w dół: każde środowisko ma własną bazę danych i pliki, a Test i Dev mogą być odświeżone kopią bazy danych Live. Wtyczka lub moduł FastComments musi zatem być aktywowany lub włączony na każdym środowisku, a jego ustawienia są przechowywane per środowisko.

Gdy Test lub Dev otrzymuje kopię bazy danych Live, kopia zawiera ustawienia FastComments zapisane na Live.

#### Wątki komentarzy na Dev i Test

Wątek komentarzy strony jest identyfikowany przez content ID, a nie przez domenę. Wtyczka WordPress używa ID wpisu, a moduł Drupal używa `drupal-<entity type>-<entity ID>`, chyba że pole ustawia niestandardowy identyfikator. Gdy Dev lub Test ma kopię bazy danych Live i używa tego samego konta FastComments, wpis na Dev lub Test pokazuje ten sam wątek komentarzy co na Live, a komentarze dodane tam pojawiają się na Live. Usuwaj testowe komentarze w panelu moderacji FastComments.

W WordPress skopiowana baza danych zawiera również token łączący wtyczkę z FastComments, więc witryna Dev lub Test prowadzi własną synchronizację komentarzy z tym samym kontem. Dezaktywuj wtyczkę na Dev i Test, gdy nie jest testowana. Dezaktywacja usuwa token z bazy danych tego środowiska i zatrzymuje tam synchronizację. Nie zmienia to Live.

#### Uśpione środowiska

Pantheon Cron nie działa na środowiskach bezczynnych, które zostały wyłączone (spun down). W WordPress synchronizacja wtyczki nie działa na środowisku, dopóki jest ono wyłączone. Widget nie zależy od crona.