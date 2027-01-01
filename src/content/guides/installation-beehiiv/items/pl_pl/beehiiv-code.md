Ten sam kod jest używany w obu kreatorach oraz na każdej stronie, która ma zawierać komentarze:

[inline-code-attrs-start title = 'Kod FastComments dla beehiiv'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="fastcomments-container">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        (function () {
            if (window.fastCommentsTimer) {
                return;
            }

            var instance, renderedContainer, renderedPath;

            function render() {
                var container = document.getElementById('fastcomments-widget');
                var path = window.location.pathname;

                if (!container || !window.FastCommentsUI) {
                    return;
                }
                if (container === renderedContainer && path === renderedPath) {
                    return;
                }
                if (instance) {
                    instance.destroy();
                }

                renderedContainer = container;
                renderedPath = path;
                instance = window.FastCommentsUI(container, {
                    tenantId: 'demo',
                    urlId: path,
                    url: window.location.origin + path,
                    pageTitle: document.title
                });
            }

            window.fastCommentsTimer = setInterval(render, 500);
            render();
        })();
    </script>
</div>
[inline-code-end]

Zamień `demo` na swój identyfikator tenant, który jest widoczny na [stronie kodu konta](https://fastcomments.com/auth/my-account/get-acct-code).

#### Wątki komentarzy

Kod używa ścieżki strony, na przykład `/community`, jako `urlId`, który identyfikuje wątek komentarzy. Parametry zapytania nie są częścią ścieżki. Czytelnik, który przejdzie z linku w e-mailu z parametrami takimi jak `utm_source`, zobaczy ten sam wątek co czytelnik, który otworzy stronę bezpośrednio.

Jeśli slug strony ulegnie zmianie, zmienia się jej ścieżka i używany jest nowy wątek.

Jeśli jedno konto FastComments jest używane dla kilku witryn beehiiv, dodaj prefiks różny dla każdej witryny, na przykład `urlId: 'my-newsletter' + path`. W przeciwnym razie strony o tej samej ścieżce na obu witrynach będą współdzielić wątek. Szczegóły znajdziesz w [URL ID](/guide-customizations-and-configuration.html#url-id).

#### Nawigacja bez przeładowania strony

Dokumentacja beehiiv nie określa, czy opublikowana witryna ładuje nowy dokument dla każdej strony, czy też skrypty są uruchamiane ponownie, gdy odwiedzający przechodzi między stronami. Kod sprawdza ścieżkę strony dwa razy na sekundę. Gdy ścieżka się zmieni, usuwa widżet i ładuje wątek dla nowej ścieżki.