Styl i zachowanie widżetu można dostosować do swojej strony, zarówno na stronie personalizacji widżetu FastComments, jak i poprzez dodanie opcji do obiektu konfiguracyjnego we fragmencie kodu.

Zobacz [dokumentację personalizacji](/guide-customizations-and-configuration.html), aby poznać dostępne opcje.

Aby wyświetlać zalogowanych użytkowników Craft jako autorów komentarzy, użyj [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure). Hash weryfikacyjny SSO to hash HMAC-SHA256 obliczony przy użyciu Twojego sekretnego klucza API FastComments, więc musi być generowany w kodzie PHP po stronie serwera i przekazywany do szablonu. Nie obliczaj go w JavaScript w przeglądarce ani nie ujawniaj sekretnego klucza API w wynikach szablonu.