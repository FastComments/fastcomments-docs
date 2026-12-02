Скопіюйте наведений нижче фрагмент. Якщо `tenantId` дорівнює `demo`, увійдіть у свій обліковий запис FastComments і перезавантажте цю сторінку, щоб фрагмент містив ваш ідентифікатор орендаря.

[inline-code-attrs-start title = 'Фрагмент FastComments для курсу LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Змінюйте це значення для кожної Embed-активності. Кожне значення є окремою гілкою коментарів.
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

Перед вставкою змініть значення `threadId`. Значення `threadId` передається віджету як `urlId`, який ідентифікує гілку коментарів. Використовуйте різне значення для кожної Embed-активності, наприклад `intro-course-lesson-1`. Дві активності з однаковим значенням показуватимуть одні й ті самі коментарі. Дивіться деталі в [URL ID](/guide-customizations-and-configuration.html#url-id).

Вставте фрагмент у поле коду навчальної активності Embed і натисніть `Save`.

Фрагмент зчитує адресу та заголовок сторінки з вікна браузера верхнього рівня, коли це можливо, а інакше — з власного вікна. Ці значення зберігаються разом із кожним коментарем і використовуються для посилань у сповіщеннях та панелі модерації.