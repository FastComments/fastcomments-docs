Копирайте следния код в изскачащия прозорец `Custom Code`:

[inline-code-attrs-start title = 'FastComments фрагмент за урок в Teachable'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Използвайте различна стойност във всеки урок.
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
                // Крос-домейн рамка не може да прочете родителската страница; запазваме стойностите на рамката.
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

Ако фрагментът съдържа `tenantId: 'demo'`, вие не сте влезли в FastComments. Влезте в профила си и копирайте фрагмента отново, или заменете `demo` с вашия tenant ID.

### Задаване на идентификатор на урока

Променете `my-course-lesson-1` със стойност, уникална за урока, например името на курса, последвано от номера на урока. Всеки урок, който използва същата стойност, показва същата нишка с коментари.

Фрагментът задава `urlId` изрично, вместо да го извлича от адреса на страницата. Това поддържа нишката с коментари на всеки урок отделна, независимо дали Teachable визуализира блока Custom Code директно в страницата на урока или в рамка. Стойностите `url` и `pageTitle`, използвани за свързване на коментарите в имейлите за известия и инструментите за модериране обратно с урока, се прочитат от страницата на урока, когато браузърът го позволява.

След като поставите кода, щракнете върху `Save`.