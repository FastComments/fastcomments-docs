Witryny, które nadal działają na Joomla 3.9 lub 3.10, używają osobnego pakietu, FastComments for Joomla 3. Ma te same funkcje, ustawienia i identyfikatory wątków co pakiet dla Joomla 4.4 i nowszych, a także zastępuje własne komentarze K2 na elementach K2.

Wymaga Joomla 3.9 lub 3.10 oraz PHP 5.6 lub nowszego. K2 jest opcjonalne.

## Instalacja pakietu Joomla 3

1. Pobierz `pkg_fastcomments-joomla3-<version>.zip` z [najnowszego wydania Joomla 3](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest).
2. W panelu administracyjnym Joomla przejdź do `Extensions > Manage > Install` i wgraj plik ZIP.
3. Przejdź linkiem z komunikatu potwierdzenia do ustawień **Content - FastComments**, wpisz swój Tenant ID i zapisz.

Pakiet instaluje wtyczkę **Content - FastComments**, wtyczkę **K2 - FastComments** oraz te same cztery moduły. Obie wtyczki są włączone po instalacji. Nowe wersje pojawiają się w `Extensions > Manage > Update`.

## Elementy K2

Po zainstalowaniu K2, FastComments wyświetla się w miejscu własnych komentarzy K2 na każdym elemencie K2, a liczby komentarzy pokazują się na listach K2. Wtyczka K2 używa ustawień **Content - FastComments** i stosuje się do własnych opcji **Comments** K2 dla każdej kategorii i elementu: element z wyłączonymi komentarzami nie otrzymuje widżetu ani liczby. Synchronizacja stron i adresy e-mail autorów działają dla elementów K2 tak samo jak dla artykułów.

Zakładka **K2** w **Content - FastComments** ustawia identyfikator wątku każdego elementu. **Item ID**, wartość domyślna, nazywa wątek samym identyfikatorem elementu K2, np. `9263`. Wtyczki K2 dla Disqus i JComments używają tego samego identyfikatora. **k2-item-ID** nazywa go natomiast `k2-item-9263`.

## Przenoszenie komentarzy K2 z Disqus

Jeśli Twoje elementy K2 używały wtyczki Disqus, pozostaw **K2 Thread Identifier** na **Item ID**. Następnie zaimportuj eksport Disqus w sekcji [Import](https://fastcomments.com/auth/my-account/manage-data/import) swojego konta FastComments i zaznacz **Use Disqus Identifiers instead of page URLs**. Każdy element K2 wyświetli wtedy swoje stare komentarze z Disqus.

## Aktualizacja do Joomla 4.4 lub nowszej

Pakiet Joomla 3 działa nadal po zaktualizowaniu rdzenia witryny do Joomla 4.4, a Joomla oferuje wtedy pakiet dla Joomla 4.4 i nowszych w `System > Update > Extensions`. Możesz go również [pobrać](https://github.com/FastComments/fastcomments-joomla/releases/latest) i zainstalować nad pakietem Joomla 3. Zachowuje ustawienia wtyczek, a artykuły zachowują swoje identyfikatory wątków i komentarze.

<sup>Uwaga!</sup> K2 działa tylko na Joomla 3, więc elementy K2 wymagają nowego domu, np. artykułów Joomla, przed aktualizacją. Aby zachować komentarze elementu po jego przeniesieniu, ustaw **Thread Identifier** nowego artykułu na stary identyfikator elementu.

Kod źródłowy i wydania znajdują się na [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy).