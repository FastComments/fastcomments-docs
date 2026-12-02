Skopiuj poniższy fragment. Jeśli `tenantId` to `demo`, zaloguj się na swoje konto FastComments i odśwież tę stronę, aby fragment zawierał identyfikator Twojej dzierżawy.

[inline-code-attrs-start title = 'Fragment kodu FastComments dla kursu LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Zmień tę wartość dla każdego działania Embed. Każda wartość to osobny wątek komentarzy.
        var threadId = 'my-course-activity-1';

        function getPageWindow() {
            try {
                if (window.top.location.href) {
                    return window.top;
                }
            } catch (e) {}
            return window;
        }

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageWindow = getPageWindow();
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: threadId,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Przed wklejeniem zmień wartość `threadId`. Wartość `threadId` jest przekazywana do widżetu jako `urlId`, który identyfikuje wątek komentarzy. Użyj innej wartości dla każdego działania Embed, na przykład `intro-course-lesson-1`. Dwa działania z tą samą wartością wyświetlą te same komentarze. Szczegóły znajdziesz w [URL ID](/guide-customizations-and-configuration.html#url-id).

Wklej fragment do pola kodu działania edukacyjnego Embed i kliknij `Save`.

Fragment odczytuje adres i tytuł strony z okna przeglądarki najwyższego poziomu, gdy to możliwe, a w przeciwnym razie z własnego okna. Te wartości są zapisywane z każdym komentarzem i używane do linków w powiadomieniach oraz panelu moderacji.