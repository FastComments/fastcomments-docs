Один и тот же код используется в обоих конструкторах и на каждой странице, где должны быть комментарии:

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

Замените `demo` на ID вашего тенанта, который отображается на [странице кода аккаунта](https://fastcomments.com/auth/my-account/get-acct-code).

#### Ветки комментариев

Код использует путь страницы, например `/community`, в качестве `urlId`, который идентифицирует ветку комментариев. Параметры запроса не являются частью пути. Читатель, перешедший по ссылке из письма с параметрами вроде `utm_source`, видит ту же ветку, что и читатель, открывший страницу напрямую.

Если slug страницы меняется, меняется и её путь, и используется новая ветка.

Если один аккаунт FastComments используется для нескольких сайтов beehiiv, добавьте префикс, отличный для каждого сайта, например `urlId: 'my-newsletter' + path`. Иначе страницы с одинаковым путём на обоих сайтах будут использовать общую ветку. Подробнее см. [URL ID](/guide-customizations-and-configuration.html#url-id).

#### Навигация без перезагрузки страницы

В документации beehiiv не указано, загружает ли опубликованный сайт новый документ для каждой страницы или скрипты запускаются заново при переходе посетителя между страницами. Код проверяет путь страницы дважды в секунду. При изменении пути он удаляет виджет и загружает ветку для нового пути.