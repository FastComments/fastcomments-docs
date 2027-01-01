Исти код се користи у оба градитеља и на свакој страници на којој треба да постоје коментари:

[inline-code-attrs-start title = 'FastComments beehiiv код'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Замените `demo` својим ID-јем закупца (tenant ID), који је приказан на [страници са кодом налога](https://fastcomments.com/auth/my-account/get-acct-code).

#### Нити коментара

Код користи путању странице, на пример `/community`, као `urlId` који идентификује нит коментара. Параметри упита нису део путање. Читалац који прати везу из имејла са параметрима као што је `utm_source` види исту нит као читалац који отвори страницу директно.

Ако се слаг (slug) странице промени, путања се мења и користи се нова нит.

Ако се један FastComments налог користи за више beehiiv сајтова, додајте префикс који је различит за сваки сајт, на пример `urlId: 'my-newsletter' + path`. У супротном, странице са истом путањом на оба сајта делиће исту нит. Погледајте [URL ID](/guide-customizations-and-configuration.html#url-id) за детаље.

#### Навигација без учитавања странице

beehiiv документација не наводи да ли објављени сајт учитава нови документ за сваку страницу, нити да ли се скрипте поново извршавају када посетилац прелази са странице на страницу. Код проверава путању странице два пута у секунди. Када се путања промени, уклања виџет и учитава нит за нову путању.