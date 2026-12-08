To jest wersja "w skrócie" instrukcji dla Joomla.

1. Pobierz `pkg_fastcomments-<version>.zip` z [najnowszego wydania](https://github.com/FastComments/fastcomments-joomla/releases/latest).
2. W panelu administracyjnym Joomla przejdź do `System > Install > Extensions` i wgraj plik ZIP.
3. Przejdź linkiem z komunikatu potwierdzenia do ustawień wtyczki. Wtyczka jest włączona po instalacji.
4. Wprowadź swój Tenant ID z [Settings > API/SSO](https://fastcomments.com/auth/my-account/api) ([EU](https://eu.fastcomments.com/auth/my-account/api)) i zapisz.
5. Otwórz dowolny artykuł na swojej stronie. Komentarze pojawią się pod treścią.

Aby logować użytkowników Joomla do komentarzy, wprowadź również swój API Secret i ustaw **SSO Mode** na **Secure**. Pakiet instaluje także cztery moduły (Widget, Recent Comments, Recent Discussions i Top Pages), które możesz umieścić w dowolnej pozycji szablonu.

Kod źródłowy i wydania znajdują się na [github.com/FastComments/fastcomments-joomla](https://github.com/FastComments/fastcomments-joomla).