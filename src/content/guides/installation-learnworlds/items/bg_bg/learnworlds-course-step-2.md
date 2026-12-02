Копирайте следния фрагмент. Ако `tenantId` е `demo`, влезте във вашия FastComments акаунт и презаредете тази страница, така че фрагментът да съдържа вашия tenant ID.

[inline-code-attrs-start title = 'FastComments LearnWorlds фрагмент за курс'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Променете тази стойност за всяка Embed активност. Всяка стойност е отделен коментарен поток.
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

Преди да поставите фрагмента, променете стойността на `threadId`. Стойността `threadId` се предава на уиджета като `urlId`, която идентифицира коментарния поток. Използвайте различна стойност за всяка Embed активност, например `intro-course-lesson-1`. Две активности с еднаква стойност показват едни и същи коментари. Вижте [URL ID](/guide-customizations-and-configuration.html#url-id) за подробности.

Поставете фрагмента в полето за код на учебната активност Embed и щракнете `Save`.

Фрагментът прочита адреса и заглавието на страницата от прозореца от най-високо ниво на браузъра, когато може, а в противен случай — от собствения си прозорец. Тези стойности се съхраняват с всеки коментар и се използват за връзки в известията и таблото за модериране.