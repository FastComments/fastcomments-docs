Скопируйте следующий фрагмент. Если `tenantId` равен `demo`, войдите в свою учетную запись FastComments и перезагрузите эту страницу, чтобы фрагмент содержал ваш tenant ID.

[inline-code-attrs-start title = 'Фрагмент FastComments для страницы LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Затем:

1. Вставьте фрагмент в поле `Embeddable script` в боковой форме.
2. Нажмите `Update`.
3. Нажмите `Save`, чтобы сохранить страницу.

LearnWorlds отображает встраивания только после обновления страницы или при предпросмотре, поэтому область комментариев может не появиться в редакторе до этого момента.

Фрагмент использует путь страницы в качестве `urlId`, поэтому один и тот же фрагмент можно вставить на несколько страниц, и каждая страница получит свою собственную ветку комментариев.