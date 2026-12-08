Rozszerzenie FastComments dla Joomla dodaje komentarze w czasie rzeczywistym, czat na żywo, czat współpracy oraz czat obrazkowy do artykułów Joomla. Działa z Joomla 4.4, 5 i 6. Dla witryn Joomla 3, w tym komentarzy na elementach K2, zobacz [Joomla 3 i K2](#joomla-3-and-k2).

Rozszerzenie to pojedynczy pakiet, który instaluje:

- **Content - FastComments**, wtyczkę, która dodaje widżet komentarzy do artykułów oraz liczniki komentarzy do list artykułów
- **FastComments - Widget**, moduł, który umieszcza komentarze, czat na żywo, czat współpracy lub czat obrazkowy na dowolnej stronie
- moduły **FastComments - Recent Comments**, **Recent Discussions** i **Top Pages**
- współdzieloną bibliotekę używaną przez wtyczkę i moduły

<div class="screenshot white-bg">
    <div class="title">Komentarze pod artykułem Joomla</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Komentarze pod artykułem Joomla" />
</div>

## Instalacja pakietu

1. Pobierz `pkg_fastcomments-<version>.zip` z [najnowszego wydania](https://github.com/FastComments/fastcomments-joomla/releases/latest). Użyj pakietu ZIP, a nie archiwów „Source code", które nie są instalowalne.
2. W panelu administracyjnym Joomla przejdź do `System > Install > Extensions`.
3. Na karcie `Upload Package File` przeciągnij plik ZIP.

Instalator sprawdza wersje Joomla i PHP, instaluje wszystkie części pakietu i włącza wtyczkę. Komunikat potwierdzenia zawiera link do ustawień wtyczki.

## Aktualizacje

Pakiet rejestruje serwer aktualizacji FastComments. Nowe wersje pojawiają się w `System > Update > Extensions` i instalują się jak każda inna aktualizacja Joomla. Ustawienia są zachowywane między aktualizacjami.

<sup>Uwaga!</sup> Rozszerzenie zależy wyłącznie od rdzenia Joomla. Nie ma innych rozszerzeń ani bibliotek do zainstalowania.