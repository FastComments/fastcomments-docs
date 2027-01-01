Скопируйте следующий код в `docs/javascripts/fastcomments.js`:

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

Замените `demo` на ID вашего тенанта, который показан в [фрагменте кода в вашем аккаунте FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Если ваш аккаунт находится в регионе ЕС, измените адрес скрипта на `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и добавьте `region: 'eu'` в объект `config`.

#### Мгновенная загрузка

Когда включена функция `navigation.instant`, Material for MkDocs заменяет содержимое страницы без её перезагрузки и повторно запускает скрипты внутри заменённого содержимого. Код FastComments находится в отдельном файле, вне заменяемого содержимого, чтобы мгновенная навигация не запускала его повторно.

Material for MkDocs предоставляет observable `document$`, который срабатывает после первой загрузки страницы и после каждой мгновенной навигации. При каждом событии код удаляет виджет предыдущей страницы и создаёт виджет для новой. `embed-v2.min.js` загружается один раз — на первой странице, где включены комментарии. Если `document$` недоступен, код выполняется после загрузки страницы.

#### Тёмный режим

Material for MkDocs хранит активную цветовую схему в атрибуте `data-md-color-scheme` элемента `<body>`. Код устанавливает `hasDarkBackground` на основе этого атрибута и обновляет виджет, когда посетитель переключает палитру.

`slate` — это тёмная цветовая схема темы. Если ваш сайт использует собственную тёмную схему, замените `slate` в функции `isDark` на имя этой схемы.