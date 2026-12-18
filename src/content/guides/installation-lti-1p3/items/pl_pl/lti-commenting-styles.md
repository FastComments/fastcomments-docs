Za każdym razem, gdy instruktor dodaje FastComments przez edytor LMS lub selektor treści (miejsce LTI Deep Linking), FastComments pyta, jakiego stylu komentowania użyć. To te same trzy style, co w naszych wtyczkach dla Moodle, Open LMS, Chamilo i Open edX.

<div class="screenshot white-bg">
    <div class="title">Selektor stylu komentowania</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="Selektor stylu komentowania FastComments z opcjami Comments, Collab Chat i Collab Chat + Comments" />
</div>

#### Comments

Dyskusja wątkowa. Użytkownicy publikują komentarze, odpowiadają, głosują i używają wzmianek. **Comments** jest domyślnie zaznaczone i dodaje ten sam wątek komentarzy co wcześniejsze wersje integracji.

Uruchomienia, które nie przechodzą przez selektor, takie jak aktywność FastComments dodana z wyboru aktywności Moodle, zawsze używają tego stylu.

#### Collab Chat

Do społecznej adnotacji tekstu do czytania. Instruktor nadaje lekturze tytuł i wkleja jej treść. Nagłówki, listy, linki, tabele i formatowanie są zachowywane, a obrazy są zachowywane, gdy ładują się przez `https`.

Studenci otwierają lekturę w LMS, zaznaczają dowolny fragment i dyskutują o nim na czacie otwierającym się tuż obok. Wszyscy w kursie widzą zaznaczone fragmenty i mogą dołączyć do każdej dyskusji. Studenci są zalogowani przez uruchomienie LTI, tak jak w przypadku komentarzy.

#### Collab Chat + Comments

Ta sama lektura z dyskusjami w tekście, plus sekcja komentarzy wątkowych poniżej, służąca do dyskusji o lekturze jako całości.

#### Uwagi dotyczące lektur

- **Każde miejsce ma własne dyskusje.** Lektura skopiowana do innego kursu lub na kolejny semestr zaczyna tam z nowymi dyskusjami. Treść lektury jest współdzielona.
- **Dodaj nową lekturę przy zmianach.** Zaznaczenia są zakotwiczone w dokładnym tekście lektury. Gdy studenci rozpoczną już dyskusję, dodaj nową lekturę dla poprawionej wersji.
- **Wklejana treść jest czyszczona.** Skrypty, style, osadzone ramki i wszystko, co nie jest zwykłym formatowaniem dokumentu, jest usuwane przy zapisie lektury. Lektury mogą mieć do około 500 KB tekstu po oczyszczeniu.
- **Obrazy ładują się z oryginalnego hosta.** Obraz wklejony do lektury jest ładowany z miejsca, w którym jest hostowany, bez wysyłania adresu strony LMS, ale ten host widzi adres IP studenta.