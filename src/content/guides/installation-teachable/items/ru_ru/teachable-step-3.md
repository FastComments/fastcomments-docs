Скопируйте следующий код во всплывающее окно `Custom Code`:

[inline-code-attrs-start title = 'Фрагмент кода FastComments для урока Teachable'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Используйте разное значение для каждого урока.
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
                // Кросс-доменный фрейм не может прочитать родительскую страницу; используем значения фрейма.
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

Если фрагмент содержит `tenantId: 'demo'`, вы не вошли в FastComments. Войдите в систему и скопируйте фрагмент снова или замените `demo` на идентификатор вашего тенанта.

### Установка идентификатора урока

Измените `my-course-lesson-1` на значение, уникальное для урока, например, название курса с номером урока. Все уроки, использующие одно и то же значение, будут показывать одну и ту же ветку комментариев.

Фрагмент задает `urlId` явно, вместо того чтобы вычислять его из адреса страницы. Это позволяет держать ветки комментариев каждого урока отдельно независимо от того, рендерит ли Teachable блок Custom Code непосредственно на странице урока или внутри фрейма. Значения `url` и `pageTitle`, используемые для привязки комментариев в письмах с уведомлениями и инструментах модерации к уроку, считываются со страницы урока, если браузер это позволяет.

После вставки кода нажмите `Save`.