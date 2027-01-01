Същият код се използва и в двата билдъра, и на всяка страница, която трябва да има коментари:

[inline-code-attrs-start title = 'FastComments код за beehiiv'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Заменете `demo` с вашия tenant ID, който е показан на [страницата с акаунт кода](https://fastcomments.com/auth/my-account/get-acct-code).

#### Нишки с коментари

Кодът използва пътя на страницата, например `/community`, като `urlId`, който идентифицира нишката с коментари. Query параметрите не са част от пътя. Читател, който последва линк от имейл с параметри като `utm_source`, вижда същата нишка като читател, който отвори страницата директно.

Ако slug-ът на страница се промени, пътят ѝ се променя и се използва нова нишка.

Ако един FastComments акаунт се използва за няколко beehiiv уебсайта, добавете префикс, който е различен за всеки сайт, например `urlId: 'my-newsletter' + path`. В противен случай страници с еднакъв път и на двата сайта споделят нишка. Вижте [URL ID](/guide-customizations-and-configuration.html#url-id) за подробности.

#### Навигация без зареждане на страница

Документацията на beehiiv не уточнява дали публикуван уебсайт зарежда нов документ за всяка страница, или дали скриптовете се изпълняват отново, когато посетител преминава между страниците. Кодът проверява пътя на страницата два пъти в секунда. Когато пътят се промени, той премахва уиджета и зарежда нишката за новия път.