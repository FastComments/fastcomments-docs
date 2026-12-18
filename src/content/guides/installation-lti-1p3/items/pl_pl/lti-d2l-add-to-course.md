Ta strona opisuje dodawanie FastComments do kursu Brightspace po tym, jak administrator zarejestrował narzędzie i utworzył deployment. Jeśli narzędzie nie jest jeszcze zarejestrowane, najpierw zapoznaj się z przewodnikiem rejestracji D2L.

<div class="screenshot white-bg">
    <div class="title">FastComments osadzony jako temat jednostki w Brightspace</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-d2l-comments-in-unit.png" alt="FastComments działający wewnątrz jednostki Brightspace, pokazujący wątki komentarzy i selektor wzmianek @" />
</div>

Brightspace oferuje dwa doświadczenia tworzenia treści: **Classic Content** oraz **New Content Experience** (nazywane również **Lessons**). Oba udostępniają FastComments, ale ścieżki w menu się różnią. Każda poniższa sekcja obejmuje oba warianty tam, gdzie się rozchodzą.

#### Lokalizowanie narzędzia FastComments

Narzędzie FastComments pojawia się w dwóch miejscach w edytorze treści kursu:

1. Selektor aktywności, dostępny przez przycisk **Add Existing** modułu/jednostki (w starszych wersjach Brightspace oznaczony jako **Add Existing Activities**). W aktualnych wersjach Brightspace FastComments pojawia się bezpośrednio w selektorze; starsze wersje umieszczają go w podmenu **External Learning Tools**. Każda z tych ścieżek dodaje FastComments jako samodzielny temat.
2. Okno dialogowe **Insert Stuff** w edytorze HTML, w sekcji **LTI Advantage**. To osadza FastComments w treści tematu HTML za pomocą przepływu LTI deep linking.

Jeśli FastComments nie pojawia się w żadnym z selektorów, deployment nie jest włączony dla jednostki organizacyjnej (org unit), do której należy kurs. Poproś administratora Brightspace, aby otworzył **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > narzędzie FastComments > **View Deployments**, otworzył deployment i dodał jednostkę organizacyjną kursu (lub jednostkę nadrzędną) w sekcji **Org Units**.

#### Dodawanie FastComments jako tematu w module

Classic Content:

1. Otwórz kurs i kliknij **Content** w pasku nawigacyjnym.
2. Wybierz moduł, który ma zawierać dyskusję (lub utwórz go przez **Add a module**).
3. Kliknij **Add Existing** (starsze wersje Brightspace: **Add Existing Activities** > **External Learning Tools**).
4. W selektorze kliknij **FastComments**. Brightspace tworzy temat w module i wraca do widoku treści.
5. Kliknij nowy temat. Zmień jego nazwę na coś opisowego, np. `FastComments Discussion`, używając wbudowanego edytora tytułu.

New Content Experience (Lessons):

1. Otwórz kurs i kliknij **Content**.
2. Otwórz jednostkę i lekcję, które mają zawierać dyskusję.
3. Kliknij **Add** > **Existing Activity** i wybierz **FastComments** (starsze wersje Brightspace: zagnieżdżone pod **External Learning Tools**).
4. Aktywność zostaje dodana do lekcji.
5. Kliknij tytuł aktywności, aby zmienić jego nazwę.

Za pierwszym razem, gdy dowolny użytkownik (instruktor lub student) otworzy temat, FastComments inicjalizuje wątek dla tego resource linka. Wątek jest powiązany z identyfikatorem resource linka, więc zmiana nazwy lub przeniesienie tematu nie zmienia tego, który wątek jest ładowany.

#### Osadzanie FastComments w treści tematu HTML

Użyj tego przepływu, gdy chcesz, aby komentarze pojawiały się pod lekturą, wideo lub inną treścią na tej samej stronie tematu, a nie jako osobny temat.

1. Otwórz lub utwórz temat HTML w module/lekcji.
2. Kliknij **Edit HTML**, aby otworzyć edytor HTML Brightspace.
3. Umieść kursor w miejscu, gdzie ma się pojawić wątek komentarzy.
4. Kliknij przycisk **Insert Stuff** (ikona puzzla na pasku narzędzi edytora).
5. W oknie dialogowym Insert Stuff przewiń do **LTI Advantage** i kliknij **FastComments**.
6. FastComments zapyta o styl komentowania. Zachowaj **Comments** dla wątku komentarzy lub wybierz **Collab Chat** (lub **Collab Chat + Comments**) i wklej tekst do czytania, aby studenci mogli go oznaczać i omawiać w treści. Kliknij **Add**. Zobacz [Style komentowania](#lti-commenting-styles).
7. Brightspace wraca do edytora HTML z blokiem zastępczym reprezentującym uruchomienie LTI. Kliknij **Save and Close** w temacie.

Gdy temat się ładuje, Brightspace zastępuje blok zastępczy ramką iframe, która automatycznie uruchamia FastComments przez LTI. Studenci widzą wątek dyskusji w treści.

Pojedynczy temat HTML może zawierać wiele osadzonych elementów FastComments z deep linkami. Każde osadzenie ma własny wątek, ponieważ każdy deep link generuje odrębny identyfikator resource linka.

#### Temat modułu vs osadzenie inline (Quicklink)

Wybierz podejście **tematu modułu**, gdy:

- Dyskusja jest główną aktywnością dla tego kroku w module.
- Chcesz, aby temat pojawiał się w spisie treści Brightspace, śledzeniu ukończenia i Class Progress.

Wybierz podejście **osadzenia inline**, gdy:

- Komentarze mają znajdować się pod inną treścią na tej samej stronie.
- Nie chcesz osobnego elementu śledzonego pod kątem ukończenia w spisie treści.

#### Widoczność, szkic i warunki udostępnienia

Nowy temat FastComments jest domyślnie widoczny dla studentów. Aby go ukryć podczas konfiguracji:

1. W edytorze treści kliknij tytuł tematu (Classic) lub menu z trzema kropkami przy aktywności (New Content Experience).
2. Ustaw status na **Draft** (Classic) lub wyłącz przełącznik **Visibility** (New Content Experience).

Tematy w stanie szkicu są niewidoczne dla studentów. Instruktorzy i asystenci nadal je widzą z odznaką „Draft".

Aby ograniczyć temat do konkretnej grupy lub sekcji:

1. Otwórz temat.
2. Kliknij menu tytułu tematu > **Edit Properties In-place** (Classic) lub **Edit** > **Restrictions** (New Content Experience).
3. W sekcji **Release Conditions** kliknij **Create**.
4. Wybierz **Group enrollment** lub **Section enrollment**, zaznacz grupę/sekcję i zapisz.

Warunki udostępnienia nakładają się na własne mapowanie ról FastComments. Studenci, którzy nie widzą tematu, nie uruchamiają LTI.

#### Co widzą studenci przy pierwszym uruchomieniu

Gdy student kliknie temat (lub załaduje temat HTML z osadzeniem):

1. Brightspace wykonuje uruchomienie LTI 1.3 w tle.
2. FastComments otrzymuje imię i nazwisko studenta, e-mail, URL awatara oraz rolę w LMS i automatycznie go loguje. Nie ma ekranu logowania FastComments.
3. Wątek komentarzy dla tego resource linka renderuje się wewnątrz ramki iframe Brightspace.

Mapowanie ról przy uruchomieniu:

- Brightspace `Administrator` staje się **administratorem** FastComments dla wątku (pełna moderacja, usuwanie, banowanie i dostęp do konfiguracji).
- Brightspace `Instructor` staje się **moderatorem** FastComments (przypinanie, ukrywanie, usuwanie, banowanie).
- Wszystkie pozostałe role (`Learner`, `TeachingAssistant` itd.) stają się zwykłymi komentującymi.

Komentarze są przypisywane do konta Brightspace studenta. Jeśli student zmieni swoje imię lub awatar w Brightspace, kolejne uruchomienie LTI zsynchronizuje zmianę.

#### Blokowanie dostępu publicznego (zalecane)

Domyślnie dane komentarzy FastComments są publicznie czytelne. Każdy, kto odgadnie URL wątku lub endpoint API, może zobaczyć jego komentarze, nawet poza Brightspace. W przypadku dyskusji kursowych niemal na pewno chcesz ograniczyć wgląd wyłącznie do zapisanych studentów.

Otwórz swoją <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stronę dostosowywania widżetu</a> i utwórz regułę z włączoną opcją **Require SSO To View Comments**, a następnie ustaw poziom bezpieczeństwa na **Secure SSO**, aby wątki mogły być ładowane wyłącznie przez podpisane uruchomienie LTI.

Zobacz [Ochrona wątków komentarzy za pomocą Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) dla pełnego opisu, w tym jak ograniczyć regułę do jednej domeny lub strony.

#### Wysokość ramki iframe i zmiana rozmiaru

FastComments wysyła postMessage `org.imsglobal.lti.frameResize` przy każdym renderowaniu wątku oraz przy zmianach treści (nowy komentarz, rozwinięcie odpowiedzi). Brightspace nasłuchuje tej wiadomości i dostosowuje wysokość ramki iframe, dzięki czemu wątek nie jest ucinany i nie pojawia się wewnętrzny pasek przewijania.

Jeśli ramka iframe pozostaje na stałej, małej wysokości:

- Upewnij się, że kurs jest ładowany przez HTTPS. Nasłuchiwacz postMessage Brightspace odrzuca ramki z mieszaną zawartością.
- Upewnij się, że żadne rozszerzenie przeglądarki nie blokuje kanału postMessage.
- W przypadku osadzeń inline w temacie HTML otaczający kod HTML nie może zawijać ramki iframe w kontener o stałej wysokości. Usuń wszelkie inline `style="height: ..."` z elementu nadrzędnego.

#### Specyficzne pułapki Brightspace

**Narzędzie nie pojawia się w selektorze Add Existing.** Deployment nie jest włączony dla jednostki organizacyjnej tego kursu. Administrator musi dodać jednostkę organizacyjną (lub jednostkę nadrzędną) do listy **Org Units** deploymentu. Sama rejestracja narzędzia nie wystarczy; deployment określa, które kursy widzą narzędzie.

**Niezgodność `deployment_id` przy uruchomieniu.** FastComments przypina (TOFU) pierwszy `deployment_id`, jaki zobaczy dla rejestracji. Jeśli administrator usunie oryginalny deployment i utworzy nowy, uruchomienia z nowego deploymentu są odrzucane z błędem niezgodności deploymentu. Rozwiązaniem jest ponowna rejestracja FastComments (wygeneruj nowy URL rejestracji (<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">pobierz go tutaj</a>) i ponownie uruchom Dynamic Registration); stary rekord konfiguracji zostaje zastąpiony.

**Narzędzie się uruchamia, ale pokazuje „Invalid LTI launch".** Kurs znajduje się w innej strukturze tenant/org niż ta objęta deploymentem, albo deployment został wyłączony po rejestracji. Sprawdź ponownie **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments > przełącznik **Enabled** oraz listę jednostek organizacyjnych deploymentu.

**Brak imion, nazwisk i ról w FastComments.** Brightspace wysyła uruchomienia LTI z roszczeniami Names and Role Provisioning Services (NRPS). Jeśli kurs został zaktualizowany ze starszego linku LTI 1.1, uruchomienie nie zawiera roszczeń `name` i `email`. Dodaj ponownie temat FastComments przez **Add Existing** (nie migruj starego linku), aby uruchomienie używało LTI 1.3.

**Osadzenie pokazuje ekran logowania zamiast automatycznego SSO.** Temat HTML został wstawiony jako zwykły `<iframe>` wskazujący na FastComments, a nie przez **Insert Stuff** > **LTI Advantage**. Zwykłe ramki iframe pomijają uruchomienie LTI i kierują użytkowników na publiczną stronę FastComments. Usuń ramkę iframe i wstaw ją ponownie przez przepływ Insert Stuff.