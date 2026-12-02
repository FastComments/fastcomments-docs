Z otwartą stroną Lesson w edytorze szablonów:

1. W lewym pasku bocznym wybierz sekcję `Lesson Body`.
2. Kliknij `Add Content` i wybierz `Code` jako typ zawartości.
3. Wklej poniższy kod do bloku Code.
4. Kliknij `Save`.

[code-example-start config = {}; title = 'Kod komentarzy Kajabi'; isFunctional = false; code-example-end]

Jeśli fragment zawiera `tenantId: 'demo'`, nie jesteś zalogowany do FastComments. Zaloguj się i skopiuj fragment ponownie, albo zastąp `demo` swoim identyfikatorem tenant.

Kod jest renderowany na każdej stronie lekcji kursu. Gdy `urlId` nie jest ustawione, widżet używa adresu bieżącej strony jako identyfikatora wątku, dzięki czemu każda lekcja ma osobny wątek komentarzy.