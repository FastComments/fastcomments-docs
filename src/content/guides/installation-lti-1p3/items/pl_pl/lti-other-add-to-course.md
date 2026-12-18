Po zarejestrowaniu FastComments na platformie, instruktorzy dodają go do treści kursu przy użyciu standardowych przepływów narzędzi zewnętrznych platformy. Ta strona obejmuje Sakai 23.x oraz Schoology Enterprise.

#### Zablokuj dostęp publiczny (zalecane)

Domyślnie dane komentarzy FastComments są publicznie odczytywalne na obu platformach. Każdy, kto odgadnie URL wątku lub endpoint API, może zobaczyć jego komentarze, nawet poza Sakai lub Schoology. W przypadku dyskusji kursowych niemal na pewno chcesz ograniczyć przeglądanie tylko do zapisanych studentów.

Otwórz swoją <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stronę dostosowywania widżetu</a> i utwórz regułę z włączoną opcją **Require SSO To View Comments**, a następnie ustaw poziom zabezpieczeń na **Secure SSO**, aby wątki mogły być ładowane wyłącznie przez podpisany launch LTI.

Zobacz [Ochrona wątków komentarzy za pomocą Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments), aby zapoznać się z pełnym przewodnikiem, w tym jak ograniczyć regułę do pojedynczej domeny lub strony.

#### Sakai

**1. Dodaj FastComments do witryny**

Osoba utrzymująca witrynę włącza narzędzie na poziomie poszczególnych witryn:

1. Otwórz witrynę i kliknij **Site Info** w lewej nawigacji.
2. Kliknij **Manage Tools**.
3. Przewiń do listy **External Tools** i włącz przełącznik **FastComments**.
4. Kliknij **Continue**, przejrzyj listę narzędzi, a następnie kliknij **Finish**.

FastComments pojawia się teraz jako element lewej nawigacji w witrynie.

**2. Zmień kolejność elementu w lewej nawigacji**

Przejdź do **Site Info** > **Tool Order**. Przeciągnij **FastComments** na żądaną pozycję i kliknij **Save**. Na tym ekranie możesz również zmienić nazwę etykiety nawigacji i ukryć ją przed studentami.

**3. Osadź w linii na stronie Lessons**

Aby umieścić FastComments bezpośrednio wewnątrz strony Lessons, a nie jako samodzielne narzędzie w lewej nawigacji:

1. Otwórz narzędzie **Lessons** w witrynie.
2. Kliknij **Add Content** > **Add External Tool**.
3. Wybierz **FastComments** z listy.
4. Jeśli FastComments reklamował Deep Linking podczas rejestracji, Sakai otworzy selektor stylu komentowania FastComments: pozostaw **Comments** lub wybierz **Collab Chat** (lub **Collab Chat + Comments**) i wklej materiał do przeczytania, a następnie kliknij **Add**. Jeśli Deep Linking nie był reklamowany, Sakai wstawi domyślny link launch z komentarzami.
5. Zapisz element Lessons.

Każde osadzone wystąpienie otrzymuje własny wątek, ograniczony do tego linku zasobu.

**4. Dostosowanie uprawnień dostępu dla studentów**

Sakai kontroluje launche narzędzi zewnętrznych poprzez Realms. Aby potwierdzić, że studenci mogą uruchomić FastComments:

1. Zaloguj się jako administrator Sakai i otwórz **Administration Workspace** > **Realms**.
2. Otwórz odpowiedni realm (na przykład `!site.template.course` lub realm konkretnej witryny).
3. Potwierdź, że rola `access` ma włączony `lti.launch` oraz że uprawnienia roli w grupie **external.tools** są przyznane.
4. Zapisz realm.

W przypadku nadpisań na poziomie witryny, osoba utrzymująca może dostosować widoczność narzędzia per rola z **Site Info** > **Tool Order**, ukrywając lub pokazując FastComments dla poszczególnych ról.

**5. Co widzą studenci**

Studenci klikają element FastComments w lewej nawigacji (lub przewijają do osadzonego bloku Lessons) i trafiają bezpośrednio do widoku wątków komentarzy. SSO jest automatyczne: Sakai przesyła tożsamość użytkownika w launchu LTI, a FastComments loguje go na jego konto Sakai.

Mapowanie ról:

- Sakai `Instructor` -> moderator FastComments
- Sakai `Admin` (administrator w Administration Workspace) -> administrator FastComments
- Sakai `Student` / `access` -> komentujący FastComments

**6. Pułapki Sakai**

- **Narzędzie niewidoczne w Manage Tools.** Jeśli FastComments nie pojawia się na liście External Tools, administrator Sakai musi otworzyć rejestr narzędzi (**Administration Workspace** > **External Tools** > **FastComments**) i ustawić **Stealthed** na `false`. Narzędzia stealthed są ukryte przed selektorem Manage Tools na poziomie witryny.
- **Launche zawodzą w przeglądarkach ze współdzieloną sesją.** Token CSRF portalu Sakai jest powiązany z sesją przeglądarki. Jeśli student jest zalogowany do dwóch witryn Sakai w różnych kartach lub ma nieaktualną sesję, launch zwraca 403. Rozwiązanie: zamknij inne karty Sakai, wyloguj się, zaloguj ponownie i uruchom ponownie. Administratorzy mogą również zwiększyć `sakai.csrf.token.cache.ttl`, jeśli dzieje się to w całym klastrze.
- **Osadzanie w ramce.** Upewnij się, że `lti.frameheight` w `sakai.properties` jest wystarczająco duże (600 lub więcej), aby wątek komentarzy nie był przycinany wewnątrz strony Lessons.

#### Schoology

Schoology Enterprise ma dwa scenariusze instalacji. Potwierdź, który z nich ma zastosowanie, zanim dodasz narzędzie do kursu.

**1. Dwa scenariusze instalacji**

- **(a) Instalacja na poziomie Enterprise.** Administrator systemu Schoology zainstalował FastComments na poziomie organizacji i przypisał go do wszystkich kursów lub do konkretnych szablonów kursów. Instruktorzy pomijają instalację i przechodzą od razu do „Add Materials".
- **(b) Samodzielna instalacja instruktora.** Instruktor instaluje narzędzie w pojedynczym kursie z **Course Options** > **External Tools** > **Install LTI Apps**. Samodzielna instalacja wymaga, aby administrator systemu najpierw zatwierdził aplikację FastComments na poziomie organizacji.

**2. Dodaj FastComments jako materiał kursowy**

Wewnątrz kursu:

1. Otwórz kurs i przejdź do **Materials**.
2. Kliknij **Add Materials** > **Add File/Link/External Tool**.
3. Wybierz **External Tool**.
4. Wybierz **FastComments** z listy zarejestrowanych narzędzi.
5. Ustaw **Name** (to, co studenci widzą na liście materiałów) oraz opcjonalny **Description**.
6. Pozostaw **Enable Grading** (przekazywanie ocen) **WYŁĄCZONE**. FastComments nie raportuje ocen do Schoology, więc włączenie przekazywania ocen utworzy pustą kolumnę w dzienniku ocen.
7. Kliknij **Submit**.

Materiał pojawia się teraz na liście materiałów kursu i otwiera wątek FastComments po kliknięciu.

**3. Osadzanie w linii za pomocą edytora Rich Text**

Jeśli administrator systemu włączył umieszczanie Deep Linking dla FastComments podczas rejestracji, instruktorzy mogą osadzić wątek komentarzy wewnątrz dowolnego pola Rich Text (instrukcje zadania, treści stron, tematy dyskusji):

1. Otwórz edytor Rich Text na docelowej stronie.
2. Kliknij ikonę **External Tool** (puzzle) na pasku narzędzi.
3. Wybierz **FastComments**.
4. W selektorze stylu komentowania FastComments pozostaw **Comments** lub wybierz styl Collab Chat i wklej materiał do przeczytania, a następnie kliknij **Add**. Zobacz [Style komentowania](#lti-commenting-styles).
5. Zapisz stronę.

Jeśli przycisk External Tool nie pojawia się w edytorze Rich Text, Deep Linking jest wyłączony dla tego narzędzia na tym tenancie. Zobacz pułapki poniżej.

**4. Widoczność i przypisania do sekcji**

Schoology ogranicza dostępność narzędzia per sekcja poprzez Course Options:

1. Z kursu kliknij **Course Options** > **External Tools**.
2. Dla każdej zainstalowanej aplikacji LTI kontrolujesz, czy jest dostępna dla wszystkich sekcji w kursie, czy tylko dla konkretnych sekcji.
3. Aby ograniczyć FastComments do wybranych sekcji, odznacz sekcje, które nie powinny widzieć narzędzia.
4. Dostęp na poziomie sekcji kontroluje również, które sekcje widzą pozycję **Add Materials** > **External Tool** dla FastComments.

**5. Co widzą studenci**

Studenci klikają materiał FastComments (lub przewijają do osadzenia w linii) i trafiają do dyskusji wątkowej. SSO jest automatyczne za pośrednictwem launchu LTI Schoology na ich koncie Schoology.

Mapowanie ról:

- Schoology `Administrator` -> administrator FastComments
- Schoology `Instructor` -> moderator FastComments
- Schoology `Student` -> komentujący FastComments

**6. Pułapki Schoology**

- **Tylko Enterprise.** Osobiste i darmowe konta Schoology nie mogą instalować narzędzi LTI 1.3. Jeśli Twój tenant jest na darmowym planie, opcja **External Tools** jest nieobecna w Course Options. Ulepsz do Schoology Enterprise, aby korzystać z FastComments.
- **Deep Linking domyślnie wyłączony przez tenanta.** Niektóre tenanty Schoology ograniczają umieszczanie Deep Linking na poziomie organizacji. W takim przypadku instruktorzy widzą tylko przepływ **Add Materials** > **External Tool**, a nie przycisk External Tool w edytorze Rich Text. Aby włączyć osadzanie w linii, administrator systemu przechodzi do **System Settings** > **Integration** > **LTI 1.3** > **FastComments** i włącza umieszczanie **Content Item / Deep Linking**, a następnie zapisuje.
- **Nadpisanie przypisania per sekcja.** Jeśli FastComments jest przypisany na poziomie enterprise, ale instruktor nie widzi go w **Add Materials**, sekcja kursu jest wykluczona z przypisania na poziomie organizacji. Poproś administratora systemu o dodanie sekcji do przypisania aplikacji FastComments.
- **Nazwa materiału a tożsamość wątku.** Zmiana nazwy materiału w Schoology nie przenosi wątku komentarzy. Wątki są kluczowane na podstawie LTI resource link ID, więc zmiana nazwy zachowuje ten sam wątek; usunięcie i ponowne utworzenie materiału tworzy nowy, pusty wątek.