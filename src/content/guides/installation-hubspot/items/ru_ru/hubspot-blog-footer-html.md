На вкладке `Templates` настроек блога есть разделы `Header HTML` и `Footer HTML`. HubSpot выводит Footer HTML через переменную HubL `standard_footer_includes`, которую шаблоны страниц и блогов обязаны размещать перед закрывающим тегом `</body>`. Код, добавленный туда, выполняется на каждой записи без редактирования шаблона записи блога.

1. В своей учетной записи HubSpot нажмите значок настроек в верхней панели навигации.
2. В левой боковой панели перейдите в `Content` > `Blog`.
3. Если в учетной записи несколько блогов, выберите нужный блог в выпадающем меню `Current view`.
4. Перейдите на вкладку `Templates`.
5. Выберите `Use custom header/footer HTML for blog posts`. Без этой опции Footer HTML также применяется к странице списка записей блога, и тогда на ней появится собственная ветка комментариев.
6. Вставьте приведенный ниже фрагмент кода в footer HTML для записей блога.
7. Нажмите `Save` в левом нижнем углу.

[inline-code-attrs-start title = 'HTML-фрагмент Footer для блога HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // Виджет вставляется после первого элемента, соответствующего этому селектору.
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

Замените `demo` на ваш ID арендатора (tenant ID), который отображается в [фрагменте кода в вашей учетной записи FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Скрипт размещает виджет после первого элемента `<article>` на странице. Если шаблон вашей записи блога не оборачивает запись в элемент `<article>`, задайте для `afterSelector` CSS-селектор, соответствующий элементу, после которого должны следовать комментарии, например контейнеру с телом записи. Если ни один элемент не совпадает, виджет добавляется в конец элемента `<main>` или в конец страницы, если элемента `<main>` нет.

Если на странице уже существует элемент с ID `fastcomments-widget`, скрипт отрисует виджет в этом элементе.

`urlId` устанавливается равным пути страницы, поэтому у каждой записи своя ветка комментариев, а параметры запроса или другой домен не создают отдельную ветку. Изменение URL-слага записи меняет её путь, что приводит к созданию новой пустой ветки для этой записи. Метод с [шаблоном записи блога с кодом](#hubspot-blog-post-template) идентифицирует ветки по ID записи вместо этого.