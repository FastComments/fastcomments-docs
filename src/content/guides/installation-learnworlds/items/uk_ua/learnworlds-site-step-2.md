Скопіюйте наведений нижче фрагмент. Якщо `tenantId` — це `demo`, увійдіть у свій обліковий запис FastComments і перезавантажте цю сторінку, щоб фрагмент містив ваш ідентифікатор орендаря.

[inline-code-attrs-start title = 'Фрагмент для сторінки FastComments у LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Далі:

1. Вставте фрагмент у поле `Embeddable script` у бічній формі.
2. Натисніть `Update`.
3. Натисніть `Save`, щоб зберегти сторінку.

LearnWorlds відображає вбудовані елементи лише після оновлення сторінки або під час попереднього перегляду, тому область коментарів може не з’явитися в редакторі до цього моменту.

Фрагмент використовує шлях сторінки як `urlId`, тому один і той самий фрагмент можна вставити на кілька сторінок, і кожна сторінка отримає власну гілку коментарів.