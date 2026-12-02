Widżet FastComments ładuje się tylko na domenach wymienionych na [stronie konfiguracji domen](https://fastcomments.com/auth/my-account/configure-domains) Twojego konta. Dodaj każdą domenę, na której otwierana jest witryna.

#### Domeny środowisk

Witryna WP Engine może mieć środowiska Production, Staging i Development. Każde środowisko ma domenę domyślną w formacie `environmentname.wpenginepowered.com` ([Zarządzanie witrynami i środowiskami](https://wpengine.com/support/environments/)). Dodaj następujące elementy na stronie konfiguracji domen:

- Domeny niestandardowe środowiska produkcyjnego, takie jak `example.com` i `www.example.com`.
- Domenę `environmentname.wpenginepowered.com` każdego środowiska staging lub development, na którym wtyczka jest aktywna.
- Domenę `environmentname.wpenginepowered.com` środowiska produkcyjnego, jeśli witryna jest otwierana pod tą domeną przed skierowaniem do niej domeny niestandardowej.

#### Kopiowanie środowisk

Kopia utworzona za pomocą `Push to` lub `Pull from` w User Portal zawiera bazę danych, gdy wybierzesz `Full` lub `Custom` z zaznaczonymi tabelami bazy danych ([Kopiowanie środowiska](https://wpengine.com/support/copy-site/)). Baza danych zawiera ustawienia wtyczki FastComments, więc środowisko staging skopiowane z produkcji używa tego samego konta FastComments i ładuje te same wątki komentarzy co produkcja, ponieważ wtyczka identyfikuje każdy wątek po identyfikatorze wpisu WordPress. Komentarze opublikowane na staging pojawiają się na stronie produkcyjnej. Usuń komentarze testowe ze strony moderacji FastComments po zakończeniu testów.

Skopiowana baza danych zawiera również token łączący wtyczkę z FastComments, więc kopia przeprowadza własną synchronizację komentarzy z tym samym kontem. Dezaktywuj wtyczkę na środowiskach staging i development, gdy nie są testowane. Dezaktywacja usuwa token z bazy danych tego środowiska i zatrzymuje tam synchronizację. Nie zmienia to strony produkcyjnej.

Konfiguracje WP Engine, takie jak wykluczenia z cache, nie są kopiowane między środowiskami. Sprawdź przełącznik `Alternate cron` na każdym środowisku osobno.