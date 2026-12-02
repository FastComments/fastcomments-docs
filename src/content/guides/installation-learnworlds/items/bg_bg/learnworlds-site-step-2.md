Копирайте следния фрагмент. Ако `tenantId` е `demo`, влезте във вашия FastComments акаунт и презаредете тази страница, така че фрагментът да съдържа вашия tenant ID.

[inline-code-attrs-start title = 'Фрагмент за страница FastComments в LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

След това:

1. Поставете фрагмента в полето `Embeddable script` в страничната форма.
2. Кликнете `Update`.
3. Кликнете `Save`, за да запазите страницата.

LearnWorlds визуализира вградените елементи само след обновяване на страницата или при преглед, така че зоната за коментари може да не се появи в редактора дотогава.

Фрагментът използва пътя на страницата като `urlId`, така че същият фрагмент може да бъде поставен на няколко страници и всяка страница получава собствена нишка за коментари.