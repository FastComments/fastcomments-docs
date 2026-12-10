SSO, czyli single-sign-on, to zestaw konwencji umożliwiających Tobie lub Twoim użytkownikom korzystanie z FastComments bez konieczności tworzenia kolejnego konta.

Zakładając, że nie zezwalasz na anonimowe komentowanie, konto jest wymagane, aby komentować za pomocą FastComments. Proces rejestracji jest bardzo prosty - użytkownik podaje jedynie swój adres e-mail podczas komentowania.
Rozumiemy jednak, że nawet to jest dodatkową barierą, której niektóre strony chcą uniknąć.

Możemy zmniejszyć tę barierę, mając tylko jeden proces logowania dla całej Twojej witryny.

### Jak to zdobyć?
Obecnie wszystkie typy kont mają dostęp do SSO. Maksymalna liczba użytkowników SSO będzie jednak różnić się w zależności od Twojego pakietu. Podobnie jak w przypadku innych funkcji, plany Plus, Business i Pro oraz wyższe zapewniają bezpośrednie wsparcie dla programistów.

Porównajmy opcje, a następnie omówimy szczegóły każdej z nich.

### Migracja użytkowników i komentarzy

Podczas migracji z platformy z SSO, takiej jak Disqus, będziesz już mieć użytkowników i ich komentarze.

Komentarze są importowane w ramach migracji, albo przez API, nasz Import UI, albo przez dział wsparcia klienta. Import UI jest preferowany, jeśli obsługuje platformę, z której
migrujesz, ponieważ zawiera obsługę błędów, ekstrakcję i przesyłanie awatarów oraz mediów, a także system monitorowania zadań wsadowych.

Sami użytkownicy są dodawani automatycznie przy pierwszym wyświetleniu wątków komentarzy. Alternatywnie mogą być dodani wcześniej przez API, ale ta praca nie daje
wielu korzyści.

Jeśli komentarze są importowane, a użytkownicy SSO nie zostali dodani ręcznie przez API, to komentarze zostaną automatycznie zmigrowane na konto użytkownika przy pierwszym
jego utworzeniu, gdy wyświetli dowolny wątek komentarzy. Będzie wtedy mógł zarządzać, edytować i usuwać komentarze, które pierwotnie napisał.

Automatyczna migracja odbywa się za pomocą adresu e-mail lub nazwy użytkownika. Niektóre platformy nie udostępniają adresów e-mail przy eksporcie, jak Disqus, więc w takim przypadku używamy nazwy użytkownika.
- Dopóki przekażesz pasującą nazwę użytkownika oraz adres e-mail w payload SSO, dodamy adres e-mail do poszczególnych obiektów komentarzy, aby powiadomienia i wzmianki działały.

Jeśli chcesz zaimportować swoje komentarze i użytkowników jednocześnie, współpracuj z działem wsparcia, aby zmigrować komentarze na konta odpowiednich użytkowników po zaimportowaniu użytkowników
przez API.

Podsumowując, najłatwiejsza ścieżka migracji to:

1. Import komentarzy.
   1. Awatary i inne media są migrowane automatycznie, jeśli korzystasz z Import UI w `Manage Data -> Imports`.
2. Konfiguracja Secure lub Simple SSO.
3. Pozwól, aby migracja odbywała się automatycznie dla każdego użytkownika przy jego pierwszym logowaniu.
   1. Zwykle dodaje to mniej niż sekundę do czasu ładowania strony, jeśli użytkownik ma mniej niż 50 tys. komentarzy.

### Użytkownicy WordPress
Jeśli korzystasz z naszego <a href="https://wordpress.org/plugins/fastcomments/" target="_blank">wtyczki WordPress</a>, nie musisz pisać żadnego kodu! Po prostu przejdź do strony Admin wtyczki, kliknij SSO Settings, a następnie Enable.

Spowoduje to uruchomienie kreatora z jednym przyciskiem, który utworzy Twój klucz API, wyśle go do Twojej instalacji WordPress i włączy SSO. Skonsolidowaliśmy to w jedno kliknięcie przycisku dla Ciebie.

Zauważ, że jeśli instalujesz wtyczkę po raz pierwszy, musisz najpierw przejść przez proces konfiguracji, zanim zobaczysz stronę admina z przyciskiem SSO Settings.

#### WordPress SSO - Moderatorzy

Zauważ, że obecnie, aby odznaka "Moderator" wyświetlała się obok Twoich moderatorów, gdy komentują za pomocą wtyczki FastComments WordPress,
muszą oni również zostać dodani jako Moderator w panelu FastComments i mieć zweryfikowany adres e-mail.

### Integracje niestandardowe

W przypadku integracji niestandardowych istnieją dwie opcje.

### Opcja pierwsza - Secure SSO

Dzięki Secure SSO, FastComments wie, że użytkownik komentujący, głosujący i czytający komentarze jest prawdziwym użytkownikiem Twojej witryny.

Dopóki tworzysz prawidłowy payload, użytkownik zawsze będzie miał płynne doświadczenie komentowania.

W Secure SSO payload SSO jest tworzony **po stronie serwera** przy użyciu uwierzytelniania HMAC, a następnie przekazywany do widżetu **po stronie klienta**.

W Secure SSO konto użytkownika jest **całkowicie oddzielone** od reszty bazy użytkowników FastComments. Oznacza to, że jeśli mamy dwóch partnerów,
Firmę A i Firmę B, każda z nich może mieć użytkownika SSO o nazwie "Bob".

#### Wymagania
- Podstawowa wiedza na temat programowania backendu.
- Podstawowa wiedza na temat pracy z tajnymi kluczami API.
- Podstawowa wiedza na temat tworzenia API lub renderowania po stronie serwera.

#### Zalety
- Bezpieczne.
- Płynne doświadczenie komentowania.

#### Wady
- Wymaga programowania backendu.

#### Aktualizacja danych użytkownika

W Secure SSO, za każdym razem, gdy przekazujesz payload użytkownika sso, aktualizujemy jego dane użytkownika o najnowsze informacje. Na przykład, jeśli
użytkownik ma nazwę `X`, a Ty przekażesz `Y` w payload SSO, jego nazwa użytkownika stanie się `Y`.

Jeśli chcesz usunąć wartości za pomocą tego podejścia, ustaw je na `null` (nie `undefined`).

#### Secure SSO API

Zapewniamy również API do interakcji z użytkownikami SSO. Zobacz [dokumentację](/guide-api.html#sso-user-structure).

Zauważ, że przy korzystaniu z Secure SSO użytkownicy są automatycznie tworzeni w tle przy ładowaniu strony. Nie musisz masowo importować swoich użytkowników.

### Opcja druga - Simple SSO

Alternatywą dla Secure SSO jest po prostu przekazanie informacji o użytkowniku do widżetu komentowania.

Podanie adresu e-mail w Simple SSO nie jest wymagane, jednak bez niego komentarze będą wyświetlane jako "Unverified".

<sup>Uwaga!</sup> Od początku 2022 roku nazwy użytkowników w Simple SSO nie muszą być unikalne w całym FastComments.com.

Idealnie, Simple SSO powinno być wybierane tylko podczas tworzenia na platformie, która nie zapewnia dostępu do backendu.

#### Wymagania
- Podstawowa wiedza na temat programowania po stronie klienta.
- Trzeba znać przynajmniej adres e-mail użytkownika.

#### Zalety
- Proste.
- Cała aktywność nadal jest weryfikowana.
- Użytkownik nigdy nie podaje swojej nazwy użytkownika ani adresu e-mail.

#### Wady
- Mniej bezpieczne niż Secure SSO, ponieważ payload po stronie klienta mógłby zostać spreparowany, aby stać się dowolnym użytkownikiem.

#### Simple SSO API

Użytkownicy automatycznie utworzeni za pomocą przepływu Simple SSO są przechowywani jako obiekty `SSOUser`. Można nimi zarządzać i uzyskiwać do nich dostęp za pomocą API `SSOUser`. Zobacz [dokumentację](/guide-api.html#sso-user-structure).