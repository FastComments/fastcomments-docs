Копирајте следећи код у `docs/javascripts/fastcomments.js`:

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

Замените `demo` вашим ID-јем закупца, који је приказан у [исечку кода у вашем FastComments налогу](https://fastcomments.com/auth/my-account/get-acct-code).

Ако је ваш налог у ЕУ региону, промените адресу скрипте у `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и додајте `region: 'eu'` у `config` објекат.

#### Тренутно учитавање

Када је функција `navigation.instant` омогућена, Material for MkDocs замењује садржај странице без поновног учитавања странице и поново покреће скрипте унутар заменљеног садржаја. FastComments код се налази у засебној датотеци, изван заменљеног садржаја, тако да тренутна навигација не покреће поново.

Material for MkDocs пружа `document$` опсервабл, који се активира након првог учитавања странице и након сваке тренутне навигације. При сваком догађају, код уклања виџет претходне странице и креира нови за нову страницу. `embed-v2.min.js` се учитава једном, на првој страници на којој су коментари омогућени. Ако `document$` није доступан, код се покреће када се страница учита.

#### Тамни режим

Material for MkDocs чува активну шему боја у атрибуту `data-md-color-scheme` елемента `<body>`. Код поставља `hasDarkBackground` из овог атрибута и ажурира виџет када посетилац користи прекидач палете.

`slate` је тамна шема боја теме. Ако ваш сајт користи прилагођену тамну шему, замените `slate` у функцији `isDark` називом те шеме.