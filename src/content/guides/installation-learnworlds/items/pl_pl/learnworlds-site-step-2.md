Skopiuj poniższy fragment. Jeśli `tenantId` to `demo`, zaloguj się na swoje konto FastComments i odśwież tę stronę, aby fragment zawierał identyfikator Twojej dzierżawy.

[inline-code-attrs-start title = 'Fragment FastComments dla strony LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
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
                urlId: pageWindow.location.pathname,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Następnie:

1. Wklej fragment do pola `Embeddable script` w panelu bocznym.
2. Kliknij `Update`.
3. Kliknij `Save`, aby zapisać stronę.

LearnWorlds renderuje osadzone elementy dopiero po zaktualizowaniu strony lub podczas podglądu, więc obszar komentarzy może nie pojawić się w edytorze do tego czasu.

Fragment używa ścieżki strony jako `urlId`, więc ten sam fragment można wkleić na wielu stronach, a każda strona otrzyma własny wątek komentarzy.