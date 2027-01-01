Скопіюйте наступний код у `docs/javascripts/fastcomments.js`:

[inline-code-attrs-start title = 'docs/javascripts/fastcomments.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var element = null;
    var config = null;
    var instance = null;
    var scriptAdded = false;

    function isDark() {
        return document.body.getAttribute('data-md-color-scheme') === 'slate';
    }

    function render() {
        var nextElement = document.getElementById('fastcomments-widget');
        if (nextElement === element) {
            return;
        }
        if (instance) {
            instance.destroy();
            instance = null;
        }
        element = nextElement;
        if (!element) {
            return;
        }
        var page = JSON.parse(element.getAttribute('data-page'));
        config = {
            tenantId: 'demo',
            urlId: page.urlId,
            pageTitle: page.pageTitle,
            hasDarkBackground: isDark()
        };
        if (page.url) {
            config.url = page.url;
        }
        instance = window.FastCommentsUI(element, config);
    }

    function onPageReady() {
        if (window.FastCommentsUI) {
            render();
            return;
        }
        if (scriptAdded || !document.getElementById('fastcomments-widget')) {
            return;
        }
        scriptAdded = true;
        var script = document.createElement('script');
        script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
        script.onload = render;
        document.body.appendChild(script);
    }

    new MutationObserver(function () {
        if (!instance || config.hasDarkBackground === isDark()) {
            return;
        }
        config.hasDarkBackground = isDark();
        instance = instance.update(config);
    }).observe(document.body, {
        attributes: true,
        attributeFilter: ['data-md-color-scheme']
    });

    if (window.document$) {
        window.document$.subscribe(onPageReady);
    } else if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', onPageReady);
    } else {
        onPageReady();
    }
})();
[inline-code-end]

Замініть `demo` на ідентифікатор вашого орендаря (tenant ID), який показано у [фрагменті коду у вашому обліковому записі FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Якщо ваш обліковий запис знаходиться в регіоні ЄС, змініть адресу скрипту на `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` та додайте `region: 'eu'` до об'єкта `config`.

#### Миттєве завантаження

Коли функцію `navigation.instant` увімкнено, Material for MkDocs замінює вміст сторінки без її перезавантаження та знову запускає скрипти всередині заміненого вмісту. Код FastComments знаходиться в окремому файлі, поза заміненим вмістом, щоб миттєва навігація не запускала його повторно.

Material for MkDocs надає спостережуваний об'єкт `document$`, який спрацьовує після першого завантаження сторінки та після кожної миттєвої навігації. При кожній події код видаляє віджет попередньої сторінки та створює новий для поточної сторінки. `embed-v2.min.js` завантажується один раз, на першій сторінці з увімкненими коментарями. Якщо `document$` недоступний, код виконується після завантаження сторінки.

#### Темний режим

Material for MkDocs зберігає активну колірну схему в атрибуті `data-md-color-scheme` елемента `<body>`. Код встановлює `hasDarkBackground` на основі цього атрибута та оновлює віджет, коли відвідувач перемикає палітру.

`slate` — це темна колірна схема теми. Якщо ваш сайт використовує власну темну схему, замініть `slate` у функції `isDark` на назву цієї схеми.