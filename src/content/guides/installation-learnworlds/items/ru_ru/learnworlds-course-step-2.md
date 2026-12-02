Скопируйте следующий фрагмент. Если `tenantId` равен `demo`, войдите в свой аккаунт FastComments и перезагрузите эту страницу, чтобы фрагмент содержал ваш идентификатор арендатора.

[inline-code-attrs-start title = 'Фрагмент FastComments для курса LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Изменяйте это значение для каждого учебного действия Embed. Каждое значение — это отдельная ветка комментариев.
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

Перед вставкой измените значение `threadId`. Значение `threadId` передается в виджет как `urlId`, который идентифицирует ветку комментариев. Используйте разные значения для каждого учебного действия Embed, например `intro-course-lesson-1`. Два действия с одинаковым значением будут показывать одни и те же комментарии. Подробности см. в разделе [URL ID](/guide-customizations-and-configuration.html#url-id).

Вставьте фрагмент в поле кода учебного действия Embed и нажмите `Save`.

Фрагмент считывает адрес и заголовок страницы из окна браузера верхнего уровня, когда это возможно, а иначе — из собственного окна. Эти значения сохраняются вместе с каждым комментарием и используются для ссылок в уведомлениях и панели модерации.