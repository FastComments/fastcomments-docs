Wklej poniższy kod do pliku w miejscu, gdzie ma się znajdować sekcja komentarzy, na przykład bezpośrednio przed zamykającym tagiem `</body>`:

[inline-code-attrs-start title = 'Kod FastComments dla Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

Po zalogowaniu do FastComments fragment kodu zawiera Twój identyfikator tenant zamiast `demo`. Jeśli nadal widnieje tam `tenantId: 'demo'`, zaloguj się i odśwież tę stronę lub zastąp `demo` swoim identyfikatorem tenant.

Element `<div>` to kontener, w którym renderuje się widżet. Aby umieścić sekcję komentarzy w innym miejscu strony, przenieś `<div>` i pozostaw dwa tagi `<script>` po nim.