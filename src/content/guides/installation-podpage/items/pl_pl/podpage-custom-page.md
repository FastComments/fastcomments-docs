1. W panelu Podpage przejdź do `Pages` i otwórz stronę niestandardową, która ma zawierać komentarze. Aby utworzyć nową stronę, przejdź do `Pages` > `Add Custom Page` i wpisz `Page Title`.
2. W edytorze treści strony kliknij przycisk `<>`, aby przełączyć się na widok źródła HTML.
3. Wklej poniższy kod w miejscu, w którym mają się pojawiać komentarze, na przykład po ostatnim akapicie strony:

[code-example-start config = {}; title = 'Kod FastComments dla Podpage'; code-example-end]

4. Kliknij `Save`.
5. Wyświetl stronę na swojej witrynie, aby potwierdzić, że widżet komentarzy się pojawia.

Jeśli jesteś zalogowany w FastComments, powyższy fragment zawiera Twój identyfikator tenant. Jeśli identyfikator tenant we fragmencie to `demo`, zaloguj się i odśwież tę stronę lub zastąp `demo` swoim identyfikatorem tenant.

Jeśli w edytorze strony włączony jest `Draft Mode`, zmiany na istniejącej stronie są zapisywane jako wersja robocza. Kliknij `Publish`, aby były widoczne dla odwiedzających.

Fragment zawiera zarówno element, do którego renderuje się widżet, jak i skrypt, który go ładuje. Nie trzeba nic dodawać do pola `Custom Javascript Code` strony ani do panelu `Custom Code` w `Design` > `Advanced Design` dla całej witryny.