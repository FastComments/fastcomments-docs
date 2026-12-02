Скопіюйте наступний код у спливаюче вікно `Custom Code`:

[inline-code-attrs-start title = 'Фрагмент FastComments для уроку Teachable'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Використовуйте різне значення для кожного уроку.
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
                // Крос-доменний фрейм не може читати батьківську сторінку; використовуйте значення фрейму.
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

Якщо фрагмент містить `tenantId: 'demo'`, ви не увійшли до FastComments. Увійдіть і скопіюйте фрагмент ще раз, або замініть `demo` на ідентифікатор вашого орендаря.

### Встановлення ідентифікатора уроку

Змініть `my-course-lesson-1` на значення, унікальне для уроку, наприклад назву курсу з номером уроку. Кожен урок, що використовує те саме значення, показує ту саму гілку коментарів.

Фрагмент явно встановлює `urlId` замість того, щоб отримувати його з адреси сторінки. Це зберігає гілки коментарів кожного уроку окремо, незалежно від того, чи відображає Teachable блок Custom Code безпосередньо на сторінці уроку, чи всередині фрейму. Значення `url` і `pageTitle`, що використовуються для посилання на коментарі в листах сповіщень та інструментах модерації, зчитуються зі сторінки уроку, якщо браузер це дозволяє.

Після вставки коду натисніть `Save`.