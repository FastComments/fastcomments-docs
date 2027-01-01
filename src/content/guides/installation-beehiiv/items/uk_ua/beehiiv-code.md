Однаковий код використовується в обох конструкторах і на кожній сторінці, де мають бути коментарі:

[inline-code-attrs-start title = 'Код FastComments для beehiiv'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="fastcomments-container">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        (function () {
            if (window.fastCommentsTimer) {
                return;
            }

            var instance, renderedContainer, renderedPath;

            function render() {
                var container = document.getElementById('fastcomments-widget');
                var path = window.location.pathname;

                if (!container || !window.FastCommentsUI) {
                    return;
                }
                if (container === renderedContainer && path === renderedPath) {
                    return;
                }
                if (instance) {
                    instance.destroy();
                }

                renderedContainer = container;
                renderedPath = path;
                instance = window.FastCommentsUI(container, {
                    tenantId: 'demo',
                    urlId: path,
                    url: window.location.origin + path,
                    pageTitle: document.title
                });
            }

            window.fastCommentsTimer = setInterval(render, 500);
            render();
        })();
    </script>
</div>
[inline-code-end]

Замініть `demo` на ваш ID орендаря, який показано на [сторінці коду акаунта](https://fastcomments.com/auth/my-account/get-acct-code).

#### Гілки коментарів

Код використовує шлях сторінки, наприклад `/community`, як `urlId`, що ідентифікує гілку коментарів. Параметри запиту не є частиною шляху. Читач, який переходить за посиланням з електронного листа з параметрами на кшталт `utm_source`, бачить ту саму гілку, що й читач, який відкриває сторінку безпосередньо.

Якщо змінюється slug сторінки, змінюється її шлях і використовується нова гілка.

Якщо один акаунт FastComments використовується для кількох сайтів beehiiv, додайте префікс, різний для кожного сайту, наприклад `urlId: 'my-newsletter' + path`. Інакше сторінки з однаковим шляхом на обох сайтах використовуватимуть спільну гілку. Дивіться деталі в [URL ID](/guide-customizations-and-configuration.html#url-id).

#### Навігація без перезавантаження сторінки

Документація beehiiv не уточнює, чи опублікований сайт завантажує новий документ для кожної сторінки, чи скрипти запускаються знову, коли відвідувач переходить між сторінками. Код перевіряє шлях сторінки двічі на секунду. Коли шлях змінюється, він видаляє віджет і завантажує гілку для нового шляху.