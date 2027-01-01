1. У порталу базе знања, идите на `Settings` > `Knowledge base site`.
2. У левом навигационом панелу отворите `Site customization` и кликните `Custom CSS & JavaScript`.
3. Изаберите картицу `JavaScript`.
4. Налепите следећи код. Ако уређивач већ садржи код, налепите га после постојећег кода.

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // Код језика подразумеваног језика ваше базе знања.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Вратите false да бисте сакрили коментаре на чланку.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Само странице чланака садрже елемент d360-article-content.
        if (!window.FastCommentsUI || !main || !document.querySelector('d360-article-content')) {
            return;
        }

        var path = window.location.pathname
            .replace('/' + DEFAULT_LANGUAGE + '/', '/')
            .replace(/\/+$/, '');
        if (path === currentPath && container && container.isConnected) {
            return;
        }

        if (instance) {
            instance.destroy();
            instance = null;
        }
        if (container) {
            container.remove();
            container = null;
        }
        currentPath = path;

        if (!shouldShowComments(path)) {
            return;
        }

        container = document.createElement('div');
        main.appendChild(container);
        instance = window.FastCommentsUI(container, {
            tenantId: TENANT_ID,
            urlId: path,
            url: window.location.origin + window.location.pathname
        });
    }

    window.addEventListener('articleload', render);

    var script = document.createElement('script');
    script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
    script.onload = render;
    document.head.appendChild(script);
})();
[inline-code-end]

5. Замените `demo` вашим ID-јем закупца (tenant ID), који је приказан у [делу кода у вашем FastComments налогу](https://fastcomments.com/auth/my-account/get-acct-code).
6. Ако подразумевани језик ваше базе знања није енглески, замените `en` његовим кодом језика.
7. Кликните `Save`.

Картица `JavaScript` прихвата само JavaScript. Не додајте `<script>` ознаке око кода.

Ако је ваш FastComments налог у ЕУ региону, учитајте скрипту са `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и додајте `region: 'eu'` у објекат који се прослеђује функцији `window.FastCommentsUI`.

Код се понаша на следећи начин:

- FastComments скрипта се учитава једном. Document360 покреће догађај `articleload` сваки пут када се садржај чланка ажурира, а `render` се извршава при сваком догађају.
- Када читалац отвори други чланак, претходни виџет се уклања помоћу `destroy()` и креира се нови виџет за нови чланак.
- Виџет се поставља на крај главног подручја садржаја, испод чланка, упита за повратне информације и сродних чланака.
- Почетна страница не садржи чланак, тако да се виџет тамо не појављује.

ID елемента `main-content` и назив елемента `d360-article-content` потичу из означавања (markup) Document360 сајтова и нису описани у Document360 документацији. Ако виџет престане да се појављује након ажурирања Document360-а, проверите да ли оба још увек постоје на страници чланка.