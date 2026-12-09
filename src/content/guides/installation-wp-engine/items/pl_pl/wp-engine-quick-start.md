1. W panelu administracyjnym WordPress środowiska WP Engine przejdź do `Plugins > Add Plugin`, wyszukaj `FastComments`, a następnie zainstaluj i aktywuj wtyczkę.
2. Kliknij `FastComments` w menu administracyjnym i dokończ konfigurację.
3. Dodaj domenę witryny oraz domenę `environmentname.wpenginepowered.com` każdego środowiska, na którym testujesz, na [stronie konfiguracji domen](https://fastcomments.com/auth/my-account/configure-domains).
4. Wyczyść pamięć podręczną stron w `WP Engine > Caching > Clear All Caches` w panelu administracyjnym WordPress, aby buforowane strony wczytywały widżet.
5. Wybierz sposób zatwierdzania komentarzy i obsługę spamu na stronie [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings).
6. Dodaj osoby sprawdzające komentarze na stronie [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators).
7. W WP Engine User Portal włącz `Alternate cron` na stronie `Utilities` środowiska, aby synchronizacja komentarzy działała zgodnie z harmonogramem.