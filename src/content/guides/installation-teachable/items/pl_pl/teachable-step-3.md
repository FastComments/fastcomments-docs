Skopiuj poniższy kod do okienka `Custom Code`:

[inline-code-attrs-start title = 'Fragment kodu FastComments dla lekcji Teachable'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Użyj innej wartości w każdej lekcji.
        var LESSON_ID = 'my-course-lesson-1';

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageUrl = window.location.href;
            var pageTitle = document.title;
            try {
                pageUrl = window.top.location.href;
                pageTitle = window.top.document.title;
            } catch (e) {
                // Ramka cross-origin nie może odczytać strony nadrzędnej; zachowaj wartości ramki.
            }
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: LESSON_ID,
                url: pageUrl,
                pageTitle: pageTitle
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Jeśli fragment kodu zawiera `tenantId: 'demo'`, oznacza to, że nie jesteś zalogowany do FastComments. Zaloguj się i skopiuj fragment kodu ponownie lub zastąp `demo` swoim identyfikatorem tenant.

### Ustawianie identyfikatora lekcji

Zmień `my-course-lesson-1` na wartość unikalną dla lekcji, na przykład nazwę kursu wraz z numerem lekcji. Każda lekcja używająca tej samej wartości wyświetla ten sam wątek komentarzy.

Fragment kodu ustawia `urlId` jawnie zamiast wywodzić go z adresu strony. Dzięki temu wątek komentarzy każdej lekcji pozostaje oddzielny, niezależnie od tego, czy Teachable renderuje blok Custom Code bezpośrednio na stronie lekcji, czy wewnątrz ramki. Wartości `url` i `pageTitle`, używane do linkowania komentarzy w e-mailach z powiadomieniami oraz narzędziach moderacji z powrotem do lekcji, są odczytywane ze strony lekcji, gdy przeglądarka na to pozwala.

Po wklejeniu kodu kliknij `Save`.