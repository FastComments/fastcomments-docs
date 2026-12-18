Ten przewodnik opisuje dodawanie FastComments do kursu Moodle 4.x po tym, jak administrator witryny zarejestrował narzędzie i ustawił jego wyświetlanie w wyborze aktywności. Jeśli FastComments nie jest jeszcze zarejestrowane, najpierw zapoznaj się z przewodnikiem rejestracji w Moodle.

#### Otwórz kurs w trybie edycji

1. Zaloguj się do Moodle jako Editing Teacher (lub wyższa rola) dla danego kursu.
2. Otwórz kurs.
3. Włącz **Tryb edycji** za pomocą przełącznika w prawym górnym rogu nagłówka kursu.

Moodle 4.x zastąpił starszą listę rozwijaną „Dodaj aktywność lub zasób" z wersji 3.x pełnoekranowym oknem wyboru aktywności. Moodle 4.5 zachowuje to samo okno wyboru, ale dodaje u góry wiersz z ulubionymi (gwiazdkami), więc przypięcie FastComments raz ułatwia dostęp w kolejnych sekcjach.

#### Dodaj aktywność FastComments

1. Przewiń do sekcji kursu (temat lub tydzień), w której ma się znaleźć dyskusja.
2. Kliknij **Dodaj aktywność lub zasób** na dole tej sekcji.
3. W oknie wyboru wybierz **FastComments**. Jeśli go nie widzisz, przejdź do sekcji z pułapkami poniżej.

Otwiera się formularz ustawień aktywności. Istotne pola:

- **Nazwa aktywności** (wymagane). Wyświetlana na stronie kursu i w dzienniku ocen. Przykład: `Week 3 Discussion`.
- **Opis aktywności**. Opcjonalny tekst wprowadzający wyświetlany nad wątkiem komentarzy.
- **Pokaż opis na stronie kursu**. Zaznacz, jeśli chcesz, aby opis był widoczny bez wchodzenia do aktywności.
- **Wstępnie skonfigurowane narzędzie**. Ustawione na `FastComments` (wybierane automatycznie przy uruchomieniu z okna wyboru). Nie zmieniaj.
- **Kontener uruchamiania**. Ustaw na **Nowe okno**. Zobacz sekcję z pułapkami, dlaczego „To samo okno" powoduje problemy w niektórych wdrożeniach Moodle.
- **URL narzędzia**, **Klucz publiczny**, **Wspólny sekret**, **Parametry niestandardowe**. Pozostaw puste. Dynamiczna rejestracja obsłużyła te ustawienia na poziomie witryny.

Przewiń na dół i kliknij **Zapisz i wróć do kursu** (lub **Zapisz i wyświetl**, aby od razu otworzyć aktywność).

Aktywność pojawia się jako wiersz w sekcji z ikoną FastComments. Studenci klikają wiersz, aby otworzyć wątek komentarzy.

#### Osadzanie FastComments w edytorze

Aby umieścić wątek wewnątrz Strony, rozdziału Książki, Lekcji lub innego zasobu korzystającego z edytora Atto lub TinyMCE:

1. Otwórz zasób w trybie edycji.
2. Umieść kursor w miejscu, gdzie ma się pojawić wątek.
3. Na pasku narzędzi edytora kliknij przycisk **LTI** / **Narzędzie zewnętrzne**. W Atto jest oznaczony jako „Insert LTI Advantage content". W TinyMCE (domyślnym w Moodle 4.3+) znajduje się w menu **Więcej** jako **Narzędzia zewnętrzne**.
4. Wybierz **FastComments** z listy narzędzi.
5. FastComments zapyta o styl komentowania. Zachowaj **Comments** dla wątku komentarzy lub wybierz **Collab Chat** (lub **Collab Chat + Comments**) i wklej tekst do przeczytania, aby studenci mogli go oznaczać i dyskutować w treści. Kliknij **Add**. Zobacz [Style komentowania](#lti-commenting-styles).
6. Edytor wstawia blok zastępczy LTI. Zapisz zasób.

Każde osadzone wystąpienie to osobny wątek powiązany z identyfikatorem elementu deep-link, więc Strona z trzema osadzeniami FastComments otrzyma trzy niezależne wątki.

#### Ograniczenie dostępu i ustawienia grup

Standardowe ustawienia aktywności Moodle mają zastosowanie do aktywności FastComments:

- **Typowe ustawienia modułu** > **Tryb grupowy**. Ustawienie na **Oddzielne grupy** lub **Widoczne grupy** samo w sobie nie dzieli FastComments na wątki per grupa. Tryb grupowy Moodle filtruje tylko dziennik ocen i listę członków. Aby uruchomić osobny wątek dla każdej grupy, dodaj jedną aktywność FastComments na grupę i użyj **Ogranicz dostęp**, aby ograniczyć każdą z nich.
- **Ogranicz dostęp** > **Dodaj ograniczenie**. Obsługuje standardowe warunki Moodle: **Data**, **Ocena**, **Grupa**, **Grupowanie**, **Profil użytkownika** oraz zagnieżdżone zestawy ograniczeń. Użyj **Grupa**, aby zablokować aktywność FastComments dla jednej grupy.
- **Ukończenie aktywności**. Ustaw na **Studenci muszą wyświetlić tę aktywność, aby ją ukończyć**, jeśli chcesz śledzić ukończenie. FastComments obecnie nie raportuje zdarzenia ukończenia z powrotem do Moodle poza samym uruchomieniem.

#### Mapowanie ról

FastComments odczytuje deklarację LTI `roles`, którą Moodle wysyła przy każdym uruchomieniu, i mapuje ją w następujący sposób:

- Moodle **Manager** lub **Site administrator** -> FastComments **admin**
- Moodle **Editing teacher** lub **Non-editing teacher** -> FastComments **moderator**
- Moodle **Student** -> FastComments **commenter**
- Moodle **Guest** -> tylko do odczytu

Administratorzy mogą usuwać dowolny komentarz, blokować użytkowników i edytować ustawienia wątku. Moderatorzy mogą usuwać i zatwierdzać komentarze w wątku, do którego się uruchomili. Niestandardowe role Moodle dziedziczą mapowanie archetypu, z którego zostały sklonowane.

#### Co widzą studenci

Studenci klikają aktywność FastComments (lub przewijają do osadzonego bloku wewnątrz Strony lub Książki). Moodle przekazuje ich tożsamość do FastComments za pośrednictwem uruchomienia LTI:

- Brak ekranu logowania. FastComments loguje ich przy użyciu konta Moodle.
- Ich nazwa wyświetlana, e-mail i awatar pochodzą z Moodle.
- Wątek jest ograniczony do `(witryna Moodle, kurs, identyfikator linku zasobu)`, więc ta sama aktywność zduplikowana do innego kursu otrzyma nowy wątek.
- Odpowiedzi wątkowane, głosowanie i powiadomienia działają tak samo jak w samodzielnym wątku FastComments.

#### Zablokuj dostęp publiczny (zalecane)

Domyślnie dane komentarzy FastComments są publicznie czytelne. Każdy, kto odgadnie URL wątku lub endpoint API, może wyświetlić jego komentarze, nawet poza Moodle. W przypadku dyskusji kursowych niemal na pewno chcesz ograniczyć wyświetlanie wyłącznie do zapisanych studentów.

Otwórz swoją <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stronę dostosowania widżetu</a> i utwórz regułę z włączoną opcją **Require SSO To View Comments**, a następnie ustaw poziom zabezpieczeń na **Secure SSO**, aby wątki mogły być ładowane wyłącznie przez podpisane uruchomienie LTI.

Zobacz [Ochrona wątków komentarzy za pomocą Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments), aby zapoznać się z pełnym przewodnikiem, w tym jak ograniczyć regułę do pojedynczej domeny lub strony.

#### Pułapki Moodle

**FastComments nie ma w oknie wyboru aktywności.** Administrator witryny zarejestrował narzędzie, ale nie ustawił **Tool configuration usage** na **Show in activity chooser and as a preconfigured tool**. Napraw to w **Administracja witryną** > **Wtyczki** > **Moduły aktywności** > **Narzędzie zewnętrzne** > **Zarządzaj narzędziami** > ikona zębatki na kafelku FastComments.

**Uruchomienie kończy się niepowodzeniem lub pokazuje pustą ramkę przy ustawieniu „To samo okno".** Ciasteczka sesji Moodle domyślnie używają `SameSite=Lax`, a niektóre przeglądarki je usuwają przy żądaniu POST między witrynami, którego LTI 1.3 używa do powrotu z FastComments. Ustaw **Kontener uruchamiania** na **Nowe okno** w aktywności. To twarde wymaganie dla osadzonego FastComments wewnątrz Strony lub Książki, ponieważ ścieżka uruchamiania osadzona w edytorze zawsze otwiera nowe okno.

**Deklaracja `iss` to URL witryny Moodle, a nie identyfikator dzierżawy.** FastComments używa URL witryny Moodle (wartości konfiguracyjnej `wwwroot`) jako wystawcy LTI. Jeśli Twoja instancja Moodle przeniesie się na nową domenę lub zmienisz `wwwroot`, istniejące wątki FastComments pozostaną powiązane ze starym wystawcą i nie będą pasować do nowych uruchomień. Zarejestruj narzędzie ponownie pod nowym URL i w razie potrzeby zmigruj wątki przez panel administracyjny FastComments.

**Kopia zapasowa i przywracanie aktywności.** Utworzenie kopii zapasowej kursu i przywrócenie go jako nowego kursu tworzy nowe identyfikatory linków zasobów, więc przywrócone aktywności FastComments zaczynają od pustych wątków. Oryginalny kurs zachowuje oryginalne wątki. To zamierzone zachowanie, a nie błąd.

**Domyślny TinyMCE w Moodle 4.5.** Moodle 4.5 dostarczany jest z TinyMCE jako domyślnym edytorem dla nowych instalacji. Przycisk Narzędzie zewnętrzne znajduje się w menu **Więcej** (`...`), a nie na głównym pasku narzędzi. Starsze witryny zaktualizowane z 4.1 zachowują Atto, chyba że administrator zmienił domyślny edytor.