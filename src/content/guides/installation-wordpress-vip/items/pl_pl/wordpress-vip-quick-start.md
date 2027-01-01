1. Dodaj wtyczkę FastComments do katalogu `/plugins` repozytorium GitHub wpcomvip aplikacji, zgodnie z opisem w [Add the Plugin to the Repository](#wordpress-vip-add-plugin).
2. Aktywuj ją, dodając `wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );` do `/client-mu-plugins/plugin-loader.php`.
3. Aby zapobiec wysyłaniu kopii bazy danych produkcyjnej do wątków komentarzy na produkcji, zdefiniuj `FASTCOMMENTS_SAFE_MODE` dla środowisk innych niż produkcyjne w `/vip-config/vip-config.php`, zgodnie z opisem w [Environments and Data Sync](#wordpress-vip-environments).
4. Scal zmiany z gałęzią, która wdraża do środowiska nieprodukcyjnego, przetestuj je, a następnie scal z gałęzią, która wdraża na produkcję.
5. W panelu administracyjnym WordPress środowiska produkcyjnego kliknij `FastComments` w menu i dokończ konfigurację.
6. Dodaj domeny witryny na [stronie konfiguracji domen](https://fastcomments.com/auth/my-account/configure-domains).
7. Wyczyść pamięć podręczną stron, które mają natychmiast wyświetlać nową sekcję komentarzy. Pozostałe strony aktualizują się po wygaśnięciu wpisu w pamięci podręcznej — domyślnie po 30 minutach.