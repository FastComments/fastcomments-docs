Копирайте следния код в `docs/javascripts/fastcomments.js`:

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

Заменете `demo` с вашия tenant ID, който е показан в [кодовия фрагмент във вашия FastComments акаунт](https://fastcomments.com/auth/my-account/get-acct-code).

Ако вашият акаунт е в EU региона, сменете адреса на скрипта с `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и добавете `region: 'eu'` към обекта `config`.

#### Незабавно зареждане

Когато функцията `navigation.instant` е активирана, Material for MkDocs заменя съдържанието на страницата без презареждане и изпълнява отново скриптовете в замененото съдържание. Кодът на FastComments е в отделен файл, извън замененото съдържание, така че незабавната навигация не го изпълнява повторно.

Material for MkDocs предоставя observable обекта `document$`, който излъчва след първоначалното зареждане на страницата и след всяка незабавна навигация. При всяко събитие кодът премахва уиджета от предишната страница и създава нов за текущата страница. `embed-v2.min.js` се зарежда веднъж, на първата страница с активирани коментари. Ако `document$` не е наличен, кодът се изпълнява при зареждане на страницата.

#### Тъмен режим

Material for MkDocs съхранява активната цветова схема в атрибута `data-md-color-scheme` на елемента `<body>`. Кодът задава `hasDarkBackground` от този атрибут и обновява уиджета, когато посетител използва превключвателя на палитра.

`slate` е тъмната цветова схема на темата. Ако вашият сайт използва персонализирана тъмна схема, заменете `slate` във функцията `isDark` с името на тази схема.