W kodzie HTML motywu znajdź tag zamykający `{/block:Posts}`. Tumblr renderuje wszystko między `{block:Posts}` a `{/block:Posts}` raz dla każdego wpisu. Wklej poniższy kod bezpośrednio przed `{/block:Posts}`:

[inline-code-attrs-start title = 'Kod FastComments dla Tumblr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

Po zalogowaniu do FastComments fragment kodu zawiera Twój identyfikator najemcy zamiast `demo`. Jeśli nadal widnieje `tenantId: 'demo'`, zaloguj się i odśwież tę stronę lub zastąp `demo` swoim identyfikatorem najemcy.

Aby sprawdzić wynik, kliknij `Update Preview`. Po zakończeniu kliknij strzałkę wstecz, a następnie `Save`.

Kod działa następująco:

- `{block:PermalinkPage}` renderuje swoją zawartość tylko na stronach bezpośrednich odnośników do wpisów, dzięki czemu widżet nie jest dodawany do stron zawierających wiele wpisów.
- `{PostID}` to numeryczny identyfikator wpisu i jest używany jako `urlId`. Wątek komentarzy pozostaje przypisany do wpisu nawet jeśli jego bezpośredni odnośnik się zmieni.
- `{JSPermalink}` zwraca bezpośredni odnośnik do wpisu jako ciąg znaków JavaScript, łącznie z cudzysłowami. Jest zapisywany jako link do wpisu w powiadomieniach i narzędziach moderacji.

Aby umieścić widżet w innym miejscu strony bezpośredniego odnośnika, przenieś kod do innej lokalizacji wewnątrz bloku `{block:Posts}`.