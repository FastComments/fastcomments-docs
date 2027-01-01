1. В портала на базата знания отидете на `Settings` > `Knowledge base site`.
2. В лявата навигационна панел отворете `Site customization` и щракнете `Custom CSS & JavaScript`.
3. Изберете раздела `JavaScript`.
4. Поставете следния код. Ако редакторът вече съдържа код, поставете го след съществуващия код.

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // Кодът на езика на езика по подразбиране на вашата база знания.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Върнете false, за да скриете коментарите на дадена статия.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Само страниците със статии съдържат елемент d360-article-content.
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

5. Заменете `demo` с вашия tenant ID, който е показан в [кодовия фрагмент във вашия FastComments акаунт](https://fastcomments.com/auth/my-account/get-acct-code).
6. Ако езикът по подразбиране на вашата база знания не е английски, заменете `en` с неговия езиков код.
7. Щракнете `Save`.

Разделът `JavaScript` приема само JavaScript. Не добавяйте тагове `<script>` около кода.

Ако вашият FastComments акаунт е в EU региона, заредете скрипта от `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и добавете `region: 'eu'` към обекта, подаден на `window.FastCommentsUI`.

Кодът се държи по следния начин:

- Скриптът на FastComments се зарежда веднъж. Document360 задейства събитието `articleload` всеки път, когато съдържанието на статията се обнови, а `render` се изпълнява при всяко събитие.
- Когато читателят отвори друга статия, предишният уиджет се премахва с `destroy()` и се създава нов уиджет за новата статия.
- Уиджетът се поставя в края на основната област със съдържание, под статията, подканата за обратна връзка и свързаните статии.
- Началната страница не съдържа статия, така че уиджетът не се появява там.

Идентификаторът на елемента `main-content` и името на елемента `d360-article-content` идват от маркирането на сайтовете на Document360 и не са описани в документацията на Document360. Ако уиджетът спре да се появява след актуализация на Document360, проверете дали и двата все още съществуват на страница със статия.