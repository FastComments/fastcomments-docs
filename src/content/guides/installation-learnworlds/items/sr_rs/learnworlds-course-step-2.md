Копирајте следећи исечак. Ако је `tenantId` `demo`, пријавите се на свој FastComments налог и поново учитајте ову страницу тако да исечак садржи ваш ID станара.

[inline-code-attrs-start title = 'FastComments LearnWorlds исечак за курс'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Промените ову вредност за сваку Embed активност. Свака вредност је засебна нита коментара.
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

Пре налепљивања, промените вредност `threadId`. Вредност `threadId` се прослеђује виџету као `urlId`, који идентификује нит коментара. Користите различиту вредност за сваку Embed активност, на пример `intro-course-lesson-1`. Две активности са истом вредношћу приказују исте коментаре. Погледајте [URL ID](/guide-customizations-and-configuration.html#url-id) за детаље.

Налепите исечак у поље за код учења активности Embed и кликните `Save`.

Исечак чита адресу и наслов странице са прозора првог нивоа прегледача када може, а у супротном са свог сопственог прозора. Ове вредности се чувају уз сваки коментар и користе се за линкове у обавештењима и контролном панелу за модерацију.