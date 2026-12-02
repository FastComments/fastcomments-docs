Aplikacje itslearning rozszerzają menu **Dodaj** kursu, a zasoby utworzone za pomocą aplikacji można dodawać do planu.

#### Dodawanie FastComments do planu

1. Otwórz kurs i kliknij tytuł planu. Jeśli planu nie ma na stronie głównej kursu, znajdź go w zakładce **Plany**.
2. W sekcji **Zasoby i aktywności** kliknij **Dodaj**.
3. Kliknij **Pokaż wszystkie**, aby wyświetlić listę wszystkich dostępnych typów zasobów.
4. Wybierz **FastComments**.
5. W ustawieniu **Widoczność** planu oraz w ustawieniach zasobu włącz opcję **Widoczne dla uczniów**.

Zasoby dodane z zakładki **Zasoby** kursu, a nie z planu, nie są dodawane do planu.

#### Tożsamość wątku

Każdy zasób FastComments ma własny wątek komentarzy, powiązany z identyfikatorem LTI resource link.
#### Blokowanie dostępu publicznego (zalecane)

Domyślnie dane komentarzy FastComments są publicznie dostępne do odczytu. Każdy, kto odgadnie adres URL wątku lub endpoint API, może wyświetlić jego komentarze, nawet poza itslearning. W przypadku dyskusji kursowych ogranicz dostęp do użytkowników, którzy uruchamiają FastComments z itslearning.

Otwórz swoją <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stronę dostosowywania widżetu</a> i utwórz regułę z włączoną opcją **Require SSO To View Comments**, a następnie ustaw poziom zabezpieczeń na **Secure SSO**, aby wątki mogły być ładowane wyłącznie przez podpisane uruchomienie LTI.

Zobacz [Ochrona wątków komentarzy za pomocą Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments), aby zapoznać się z pełnym przewodnikiem, w tym z tym, jak ograniczyć regułę do pojedynczej domeny lub strony.