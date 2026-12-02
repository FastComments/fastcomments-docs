У вкладці `Templates` налаштувань блогу є розділи `Header HTML` та `Footer HTML`. HubSpot виводить Footer HTML через HubL-змінну `standard_footer_includes`, яку шаблони сторінок і блогу зобов'язані розміщувати перед закриваючим тегом `</body>`. Код, доданий туди, виконується на кожному пості без редагування шаблону блог-посту.

1. У своєму обліковому записі HubSpot натисніть на іконку налаштувань у верхній панелі навігації.
2. У лівій бічній панелі перейдіть до `Content` > `Blog`.
3. Якщо в обліковому записі кілька блогів, виберіть потрібний блог у випадаючому меню `Current view`.
4. Натисніть на вкладку `Templates`.
5. Виберіть `Use custom header/footer HTML for blog posts`. Без цієї опції Footer HTML також застосовуватиметься до сторінки списку постів блогу, яка тоді показуватиме власну гілку коментарів.
6. Вставте наведений нижче фрагмент у footer HTML для блог-постів.
7. Натисніть `Save` у нижньому лівому куті.

[inline-code-attrs-start title = 'Фрагмент Footer HTML для блогу HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // Віджет вставляється після першого елемента, що відповідає цьому селектору.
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

Замініть `demo` на ваш tenant ID, який показано у [фрагменті коду у вашому обліковому записі FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Скрипт розміщує віджет після першого елемента `<article>` на сторінці. Якщо ваш шаблон блог-посту не загортає пост в елемент `<article>`, встановіть для `afterSelector` CSS-селектор, що відповідає елементу, після якого мають бути коментарі, наприклад контейнеру тіла посту. Якщо жоден елемент не відповідає, віджет додається в кінець елемента `<main>`, або в кінець сторінки, якщо елемента `<main>` немає.

Якщо елемент з ID `fastcomments-widget` уже існує на сторінці, скрипт відрендерить віджет саме в цей елемент.

`urlId` встановлюється на шлях сторінки, тому кожен пост має власну гілку коментарів, а параметри запиту або інший домен не створюють окрему гілку. Зміна URL-слагу посту змінює його шлях, що запускає нову, порожню гілку для цього посту. Метод із [закодованим шаблоном блог-посту](#hubspot-blog-post-template) натомість ідентифікує гілки за ID посту.