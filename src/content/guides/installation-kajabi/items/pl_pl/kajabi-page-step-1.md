Strony internetowe i strony docelowe (landing pages) w Kajabi obsługują blok Custom Code. Kajabi uruchamia JavaScript w tym bloku, gdy jest on opakowany w tagi `<script>`, co obejmuje fragment kodu FastComments.

1. Z poziomu Dashboardu otwórz zakładkę `Website` i otwórz stronę w edytorze stron. Strony docelowe znajdują się w sekcji `Website` > `Landing Pages`.
2. Otwórz sekcję, w której mają pojawić się komentarze, i kliknij `Add block`.
3. Wybierz `Custom Code`.
4. Wklej poniższy kod w polu `Code`.
5. Zapisz stronę.

[code-example-start config = {}; title = 'Kod komentarzy dla strony Kajabi'; isFunctional = false; code-example-end]

Każda strona otrzymuje własny wątek komentarzy, identyfikowany na podstawie adresu strony.

Nie wklejaj fragmentu kodu w obszarze `Custom Code` w zakładce `Settings` strony. Kajabi nie akceptuje tagów `<script>` w tym polu.