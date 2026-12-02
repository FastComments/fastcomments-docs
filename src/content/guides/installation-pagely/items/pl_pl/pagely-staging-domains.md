Widżet FastComments ładuje się tylko na domenach wymienionych na [stronie konfiguracji domen](https://fastcomments.com/auth/my-account/configure-domains) Twojego konta. Dodaj każdą domenę, na której otwierana jest witryna, w tym nazwy hostów produkcyjnych, stagingowych i podglądowych.

#### Adresy URL podglądu

Aplikacja bez domeny głównej jest serwowana na subdomenie `*.pressdns.com` w trybie podglądu, a wszystkie buforowanie jest wyłączone na adresach URL podglądu ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Aby przetestować FastComments na adresie URL podglądu, dodaj tę nazwę hosta na stronie konfiguracji domen.

#### Witryny stagingowe

Witryna stagingowa Pagely to osobna aplikacja z własną domeną główną, zazwyczaj subdomeną taką jak `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Dodaj domenę stagingową na stronie konfiguracji domen.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) kopiuje zarówno pliki, jak i bazę danych, więc witryna stagingowa sklonowana z produkcji zachowuje ustawienia wtyczki FastComments. Witryna stagingowa używa wtedy tego samego konta FastComments i ładuje te same wątki komentarzy co produkcja, ponieważ wtyczka identyfikuje każdy wątek po identyfikatorze wpisu WordPress. Komentarze opublikowane na stagingu pojawiają się na stronie produkcyjnej. Po zakończeniu testów usuń komentarze testowe ze strony moderacji FastComments.

Skopiowana baza danych zawiera również token łączący wtyczkę z FastComments, więc witryna stagingowa prowadzi własną synchronizację komentarzy na tym samym koncie. Dezaktywuj wtyczkę na stagingu, gdy nie jest testowana. Dezaktywacja usuwa token z bazy danych stagingowej i zatrzymuje tam synchronizację. Nie zmienia to strony produkcyjnej.

#### Aliasy domen

Jeśli witryna odpowiada na dodatkowych domenach dodanych w Atomic w zakładce `Domains` aplikacji ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), takich jak `www.example.com`, dodaj każdy alias również na stronie konfiguracji domen.