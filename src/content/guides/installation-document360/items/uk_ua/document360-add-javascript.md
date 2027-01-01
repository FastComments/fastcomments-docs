1. У порталі бази знань перейдіть до `Settings` > `Knowledge base site`.
2. У лівій панелі навігації відкрийте `Site customization` і натисніть `Custom CSS & JavaScript`.
3. Виберіть вкладку `JavaScript`.
4. Вставте наведений нижче код. Якщо редактор уже містить код, вставте його після наявного коду.

[inline-code-attrs-start title = 'JavaScript для Document360 FastComments'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // Код мови за замовчуванням вашої бази знань.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Поверніть false, щоб приховати коментарі в статті.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Лише сторінки статей містять елемент d360-article-content.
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

5. Замініть `demo` на ідентифікатор вашого орендаря (tenant ID), який показано у [фрагменті коду у вашому обліковому записі FastComments](https://fastcomments.com/auth/my-account/get-acct-code).
6. Якщо мовою за замовчуванням вашої бази знань не є англійська, замініть `en` на її мовний код.
7. Натисніть `Save`.

Вкладка `JavaScript` приймає лише JavaScript. Не додавайте теги `<script>` навколо коду.

Якщо ваш обліковий запис FastComments знаходиться в регіоні ЄС, завантажуйте скрипт із `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` і додайте `region: 'eu'` до об'єкта, що передається у `window.FastCommentsUI`.

Код працює так:

- Скрипт FastComments завантажується один раз. Document360 генерує подію `articleload` щоразу, коли вміст статті оновлюється, і `render` виконується при кожній події.
- Коли читач відкриває іншу статтю, попередній віджет видаляється за допомогою `destroy()`, а для нової статті створюється новий віджет.
- Віджет розміщується в кінці основної області вмісту, під статтею, запитом на зворотний зв'язок і пов'язаними статтями.
- Головна сторінка не містить статті, тому віджет там не з'являється.

Ідентифікатор елемента `main-content` та назва елемента `d360-article-content` походять із розмітки сайтів Document360 і не описані в документації Document360. Якщо віджет перестане з'являтися після оновлення Document360, перевірте, чи обидва елементи все ще існують на сторінці статті.