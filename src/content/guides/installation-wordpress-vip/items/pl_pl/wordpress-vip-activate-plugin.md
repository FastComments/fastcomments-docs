WordPress VIP zaleca aktywację wtyczek w kodzie. Wtyczka, która nie jest aktywowana w kodzie, może zostać aktywowana na ekranie `Plugins` w panelu administracyjnym WordPress.

#### Aktywacja w kodzie

Dodaj następującą linię do `/client-mu-plugins/plugin-loader.php` i zatwierdź ją na tej samej gałęzi co wtyczka:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

Ścieżka do głównego pliku jest wymagana. `wpcom_vip_load_plugin( 'fastcomments' )` szuka plików `fastcomments/fastcomments.php` lub `fastcomments/plugin.php`, a wtyczka nie posiada żadnego z nich.

Po wdrożeniu ekran `Plugins` pokazuje FastComments jako włączoną za pomocą kodu, bez linków `Activate` i `Deactivate`.

Hooki aktywacyjne nie są uruchamiane dla wtyczek aktywowanych w kodzie ([Activate a plugin through code](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). Wtyczka FastComments nie zależy od swojego hooka aktywacyjnego. Tworzy tabele bazy danych i planuje zdarzenie synchronizacji przy pierwszym żądaniu WordPress po jej załadowaniu, więc nie musi być najpierw aktywowana na ekranie `Plugins`.

#### Aktywacja na ekranie Plugins

Bez linii w `plugin-loader.php` przejdź do `Plugins` w panelu administracyjnym WordPress każdego środowiska i kliknij `Activate` pod FastComments. Ta aktywacja jest zapisywana w bazie danych środowiska, więc synchronizacja danych z innego środowiska ją nadpisze.

#### Multisite

Wtyczka załadowana za pomocą `wpcom_vip_load_plugin()` jest aktywna na każdej stronie sieci multisite. Każda strona łączy się z FastComments osobno, a strona nie kontaktuje się z FastComments, dopóki administrator nie otworzy konfiguracji FastComments na tej stronie. Strony, które nie są połączone, zachowują system komentarzy WordPress.

Aby załadować wtyczkę tylko na wybranych stronach, sprawdź identyfikator strony:

[inline-code-attrs-start title = 'Załadowanie wtyczki na wybranych stronach sieci'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]