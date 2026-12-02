Копирајте следећи код у искачући прозор `Custom Code`:

[inline-code-attrs-start title = 'FastComments Teachable исечак за лекцију'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Use a different value in each lesson.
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
                // A cross-origin frame cannot read the parent page; keep the frame's values.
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

Ако исечак садржи `tenantId: 'demo'`, нисте пријављени на FastComments. Пријавите се и поново копирајте исечак, или замените `demo` са вашим ID-јем тенаанта.

### Постављање ID-ја лекције

Промените `my-course-lesson-1` на вредност која је јединствена за лекцију, као што је назив курса праћен бројем лекције. Свака лекција која користи исту вредност приказује исти низ коментара.

Исечак експлицитно поставља `urlId` уместо да га изводи из адресе странице. Ово одржава низ коментара сваке лекције одвојеним без обзира да ли Teachable приказује блок Custom Code директно на страници лекције или унутар фрејма. Вредности `url` и `pageTitle`, које се користе за повезивање коментара у имейлима за обавештења и алатима за модерацију са лекцијом, читају се са странице лекције када то прегледач дозвољава.

Када налепите код, кликните на `Save`.