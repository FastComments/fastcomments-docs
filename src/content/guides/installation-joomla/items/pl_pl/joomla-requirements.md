- Joomla 4.4 lub nowszy, w tym Joomla 5 i 6
- PHP 7.4 lub nowszy na Joomla 4.4 oraz PHP 8.1 lub nowszy na Joomla 5 i 6, zgodnie z wymaganiami samego Joomla
- Konto [FastComments](https://fastcomments.com). Bezpieczne SSO, synchronizacja stron i adresy e-mail autorów wymagają również Twojego API Secret.

Dla Joomla 3.9 i 3.10 użyj zamiast tego [pakietu Joomla 3](#joomla-3-and-k2).

Rozszerzenie zależy wyłącznie od rdzenia Joomla. Skrypty są ładowane przez Web Asset Manager Joomla bez skryptów inline, więc widżet działa przy ścisłej polityce Content Security Policy.

Fallback `<noscript>` wyświetla komentarze renderowane po stronie serwera odwiedzającym i robotom bez obsługi JavaScript.