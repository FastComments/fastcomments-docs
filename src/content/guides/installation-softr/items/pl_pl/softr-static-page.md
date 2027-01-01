Te kroki dotyczą aplikacji Softr Classic.

1. Otwórz aplikację w Softr Studio i przejdź do strony, która ma zawierać komentarze.
2. Dodaj blok i wybierz `Static`, a następnie `Custom code`.
3. Otwórz ustawienia bloku i wklej następujący kod:

[code-example-start config = {}; title = 'Kod FastComments dla Softr'; code-example-end]

Jeśli jesteś zalogowany w FastComments, powyższy fragment zawiera Twój identyfikator tenant. Jeśli identyfikator tenant we fragmencie to `demo`, zaloguj się i odśwież tę stronę, lub zastąp `demo` swoim identyfikatorem tenant.

Kliknij `Preview`, aby sprawdzić stronę, a następnie opublikuj aplikację.

Widżet identyfikuje wątek komentarzy na podstawie adresu URL strony, więc ten sam kod można dodać do kilku stron statycznych, a każda strona będzie miała własny wątek. Dla strony zawierającej blok Item Details użyj zamiast tego kodu [item details](#softr-item-details).