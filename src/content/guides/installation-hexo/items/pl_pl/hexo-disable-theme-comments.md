Wiele motywów Hexo zawiera ustawienia dla zewnętrznych systemów komentarzy. Jeśli Twój motyw już renderuje sekcję komentarzy, wyłącz ją w konfiguracji motywu, aby posty nie wyświetlały dwóch sekcji komentarzy.

Domyślny motyw, `landscape`, renderuje sekcję komentarzy na postach, gdy ustawiono `disqus_shortname`, lub gdy `valine.enable` ma wartość `true`, a `appId` i `appKey` Valine są ustawione. Aby je wyłączyć, usuń wartość `disqus_shortname` i ustaw `valine.enable` na `false` w konfiguracji motywu (`_config.landscape.yml` w katalogu głównym witryny lub własny `_config.yml` motywu).

W przypadku innych motywów zapoznaj się z dokumentacją motywu, aby poznać nazwę jego ustawień komentarzy.