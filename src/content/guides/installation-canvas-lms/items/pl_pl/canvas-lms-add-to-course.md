#### Jak komentarze pojawiają się w Twoich kursach

Po włączeniu integracji LTI i zainstalowaniu aplikacji zewnętrznej FastComments działa automatycznie na podstawie skonfigurowanych placementów:

#### Widok zadania

Jeśli placement **Assignment View** jest włączony, komentarze pojawiają się automatycznie pod każdym zadaniem w kursie. Studenci i instruktorzy widzą wątkowaną sekcję komentarzy przy przeglądaniu zadania. Nie jest wymagana żadna dodatkowa konfiguracja dla poszczególnych zadań.

Każde zadanie otrzymuje własny, oddzielny wątek komentarzy.

#### Przycisk Rich Content Editor

Jeśli placement **Editor Button** jest włączony, instruktorzy mogą dodać FastComments do dowolnej treści korzystającej z Rich Content Editor:

1. Edytuj **stronę**, **quiz** lub **ogłoszenie**.
2. Na pasku narzędzi Rich Content Editor kliknij przycisk **FastComments**.
3. Wybierz styl komentowania: **Comments**, **Collab Chat** lub **Collab Chat + Comments**. Dla stylów Collab Chat nadaj lekturze tytuł i wklej jej tekst. Zobacz [Style komentowania](#canvas-lms-commenting-styles).
4. Kliknij **Add**. FastComments zostanie osadzony w treści.
5. Zapisz stronę.

Gdy studenci otwierają stronę, osadzony FastComments ładuje się z wątkiem unikalnym dla tej strony.

**Widzisz link FastComments zamiast osadzonej treści?** Przed grudniem 2026 przycisk edytora wstawiał link do dyskusji zamiast ją osadzać. Te linki nadal działają: studenci mogą z nich otworzyć dyskusję. Aby ją osadzić na stronie, dodaj FastComments ponownie za pomocą przycisku edytora. Osadzony wątek będzie nowym, więc zachowaj stary link, jeśli zawiera już dyskusję, którą studenci powinni nadal mieć dostęp.

#### Moduły

Instruktorzy mogą również dodać FastComments jako element modułu — to standardowy sposób przypisywania lektury Collab Chat:

1. Otwórz stronę **Modules** kursu.
2. Kliknij **+** przy module, aby dodać element, i wybierz **External Tool**.
3. Kliknij **FastComments** na liście.
4. Wybierz styl komentowania, a dla Collab Chat nadaj lekturze tytuł i wklej jej tekst. Kliknij **Add**.
5. Kliknij **Add Item**. Opublikuj element, gdy będziesz gotowy, aby studenci go zobaczyli.

Canvas wyświetla tytuł strony elementu modułu na podstawie tytułu lektury. Studenci otwierają element i widzą lekturę z dołączonym Collab Chat.

**FastComments nie jest widoczny na liście External Tool?** Placement elementu modułu został dodany w grudniu 2026. Canvas odczytuje placementy narzędzia przy zapisywaniu Developer Key, więc klucze utworzone wcześniej oferują tylko placementy Assignment View i Editor Button. Administrator Canvas może go dodać, otwierając **Admin > Developer Keys**, edytując klucz FastComments i zapisując go ponownie, aby Canvas ponownie wczytał konfigurację z Twojego Configuration URL. Jeśli FastComments został zainstalowany wcześniej przez Dynamic Registration, <a href="https://fastcomments.com/auth/my-account/help" target="_blank">skontaktuj się z nami</a>, a pomożemy Ci dodać placement. W międzyczasie przycisk edytora już oferuje wszystkie style komentowania.

#### Automatyczne SSO

W każdym placementcie studenci są automatycznie zalogowani przez swoje konto Canvas. Imiona, e-maile i awatary są synchronizowane podczas uruchomienia LTI — nie jest potrzebne osobne logowanie.

#### Zablokuj publiczny dostęp (zalecane)

Domyślnie dane komentarzy FastComments są publicznie dostępne do odczytu. Każdy, kto odgadnie URL wątku lub endpoint API, może wyświetlić jego komentarze, nawet poza Canvas. W przypadku dyskusji kursowych niemal na pewno chcesz ograniczyć dostęp tylko do zapisanych studentów.

Otwórz swoją <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stronę personalizacji widżetu</a> i utwórz regułę z włączoną opcją **Require SSO To View Comments**, a następnie ustaw poziom bezpieczeństwa na **Secure SSO**, aby wątki mogły być ładowane wyłącznie przez podpisane uruchomienie LTI.

Zobacz [Ochrona wątków komentarzy za pomocą Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments), aby zapoznać się z pełnym przewodnikiem, w tym jak ograniczyć regułę do pojedynczej domeny lub strony.