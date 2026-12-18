Integracja FastComments LTI 1.3 opiera się na zasadzie minimalnych uprawnień: wykorzystuje wyłącznie claims z launchu wymagane do identyfikacji użytkownika, przypisania komentarzy do właściwego kursu i zasobu oraz zastosowania uprawnień opartych na rolach.

Dalsza część tej strony opisuje każdy claim wykorzystywany przez integrację, każdą usługę LTI Advantage, o którą nie jest wysyłane żądanie, oraz każdą kategorię danych, które nie są zbierane. Osoby dokonujące przeglądu bezpieczeństwa i zakupów mogą bezpośrednio skorzystać z odpowiedzi zawartych w poniższych tabelach.

## Elementy Danych Otrzymywane z LMS

Każdy launch LTI 1.3 zawiera podpisany JWT od LMS. FastComments wyodrębnia z tego JWT następujące claims i nie używa niczego innego:

| Pole | Claim LTI | Cel | Wymagane | Przechowywane |
|-------|-----------|---------|----------|--------|
| Identyfikator użytkownika | `sub` | Spójna identyfikacja użytkownika w kolejnych launchach, dzięki czemu ta sama osoba jest powiązana z tym samym użytkownikiem SSO FastComments | Tak | Tak, jako część stabilnego wewnętrznego identyfikatora SSO |
| Nazwa wyświetlana | `name` | Atrybucja wyświetlana obok komentarzy użytkownika | Tak (w przypadku braku stosowany jest fallback "LMS User") | Tak |
| Email | `email` | Dopasowanie kont, powiadomienia, moderacja, korespondencja z pomocą techniczną | Opcjonalne (integracja działa bez niego) | Tak, jeśli podany |
| URL awatara | `picture` | Wyświetlany przy komentarzach użytkownika | Opcjonalne | Tylko URL; FastComments nie pobiera ani nie hostuje ponownie obrazu |
| Role | `https://purl.imsglobal.org/spec/lti/claim/roles` | Określa, czy użytkownik jest administratorem, instruktorem (moderatorem) czy uczniem | Tak | Wygenerowane flagi `isAdmin` / `isModerator` w sesji SSO |
| Kontekst kursu | `https://purl.imsglobal.org/spec/lti/claim/context` (`id`, `title`) | Powiązanie wątku komentarzy z właściwym kursem w LMS | Tak | Tak, jako część rozwiązany identyfikator strony |
| Resource link | `https://purl.imsglobal.org/spec/lti/claim/resource_link` (`id`) | Powiązanie komentarzy z właściwą aktywnością lub miejscem umieszczenia narzędzia w kursie | Tak, jeśli obecny | Tak, jako część rozwiązany identyfikator strony |
| Deployment ID | `https://purl.imsglobal.org/spec/lti/claim/deployment_id` | Kieruje launch do właściwej konfiguracji tenanta FastComments | Tak | Tak, w rekordzie konfiguracji FastComments LTI |

## Claims i Zakresy Deklarowane przy Rejestracji

Podczas Dynamic Registration LTI 1.3 FastComments rejestruje się z `scope: ""` (brak dodatkowych zakresów OAuth) i deklaruje wyłącznie następujące claims OpenID Connect:

`iss`, `sub`, `name`, `email`, `picture`

Rejestruje dwa typy wiadomości:

- `LtiResourceLinkRequest` - standardowy launch kursu do FastComments.
- `LtiDeepLinkingRequest` - pozwala instruktorom umieścić narzędzie FastComments wewnątrz kursu.

Żadne dodatkowe tokeny dostępu nie są wymagane od LMS.

## Usługi LTI Advantage, o Które Nie Jest Wysyłane Żądanie

| Usługa / zakres | Czy wymagana? | Powód |
|------------------|------------|--------|
| Names and Role Provisioning Services (NRPS) | Nie | Integracja nie potrzebuje listy uczestników kursu; tożsamość użytkownika przychodzi z każdym launchem |
| Assignment and Grade Services (AGS) - zakresy lineitem, score, result | Nie | Integracja nie jest zintegrowana z dziennikiem ocen |
| Deep Linking poza standardowym powrotem z umieszczania | Brak dodatkowych danych | Deep linking jest używany wyłącznie do umieszczania narzędzia przez instruktora; żadna treść kursu nie jest wyliczana. W przypadku stylów Collab Chat FastComments przechowuje tytuł i tekst, które instruktor wkleja we własnym pickerze, a nie cokolwiek odczytanego z LMS |

## Dane, Które Nie Są Zbierane

Poza samym LTI FastComments nie wymaga ani nie otrzymuje od LMS ani użytkownika następujących danych:

| Kategoria | Czy zbierane? |
|----------|------------|
| Oceny uczniów | Nie |
| Przesłane zadania | Nie |
| Rejestry obecności | Nie |
| Pełne listy uczestników kursów | Nie |
| Identyfikatory rządowe | Nie |
| Data urodzenia | Nie |
| Adres pocztowy lub numer telefonu | Nie |
| Informacje finansowe | Nie |
| Dane logowania administratora LMS | Nie |

## Granice Dostępu

- FastComments otrzymuje dane wyłącznie w ramach autoryzowanego launchu LTI 1.3 podpisanego przez zarejestrowane klucze LMS. Integracja nie odwołuje się do LMS w celu uzyskania dodatkowych informacji.
- Tokeny launchu są jednorazowe i krótkotrwałe. Tokeny powtórnie użyte lub wygasłe są odrzucane.
- Administratorzy LMS kontrolują, gdzie narzędzie jest wdrażane w ich platformie. Na przykład D2L Brightspace obsługuje ograniczanie per-deployment do jednostek organizacyjnych (org-unit) oraz ustawienia zabezpieczeń per-deployment, co pozwala administratorom ograniczyć narzędzie do konkretnych kursów lub jednostek organizacyjnych zamiast udostępniać je globalnie. Moodle, Blackboard, Sakai i Schoology oferują równoważne mechanizmy kontroli per-deployment w swoich implementacjach LTI 1.3.

## Przechowywanie i Retencja

FastComments przechowuje dane pochodzące z LTI przez czas trwania aktywnej usługi komentowania oraz zgodnie z ustawieniami retencji skonfigurowanymi przez klienta. Dane komentarzy są przechowywane w produkcyjnym magazynie szyfrowanym w spoczynku. W przypadku zakończenia konta lub pisemnego żądania usunięcia FastComments usuwa lub anonimizuje dane klienta zgodnie z obowiązującą umową.

Pełne informacje o przechowywaniu i obsłudze danych znajdują się w <a href="https://fastcomments.com/privacy-policy" target="_blank">Polityce Prywatności FastComments</a>.

## Częstotliwość Przeglądów

Każda nowa funkcja LTI, która wymagałaby dodatkowych claims, zakresów lub usług LTI Advantage, jest przeglądana przed wydaniem w celu potwierdzenia, że wymagany dostęp jest konieczny i proporcjonalny do wdrażanej funkcji.

## Krótkie Oświadczenie do Kwestionariuszy Bezpieczeństwa

> FastComments stosuje zasadę minimalnych uprawnień i minimalizacji danych w swojej integracji LTI 1.3. Integracja wykorzystuje wyłącznie claims z launchu LTI wymagane do uwierzytelnienia użytkownika (`sub`, `name`, `email`, `picture`), określenia jego roli oraz identyfikacji kursu i zasobu, do których należą komentarze. FastComments nie wymaga Names and Role Provisioning Services, Assignment and Grade Services, danych dziennika ocen, obecności, pełnych list uczestników ani dostępu administracyjnego do LMS. Administratorzy LMS zachowują kontrolę nad tym, w których jednostkach organizacyjnych, kursach i wdrożeniach narzędzie jest dostępne.