Скопіюйте наступний код у `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Скрипт FastComments для Hexo'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo.extend.injector.register('body_end', `
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.createElement('div');
        container.id = 'fastcomments-widget';
        var article = document.querySelector('article');
        if (article) {
            article.insertAdjacentElement('afterend', container);
        } else {
            document.body.appendChild(container);
        }
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
`, 'post');
[inline-code-end]

Якщо ви увійшли до FastComments, наведений вище фрагмент містить ваш tenant ID. В іншому випадку замініть `demo` на ваш tenant ID.

Скрипт працює наступним чином:

- `hexo.extend.injector.register` вставляє HTML перед тегом, що закриває `</body>`, на кожній згенерованій сторінці.
- Третій аргумент, `post`, обмежує вставку лише сторінками постів — це сторінки, для яких допоміжна функція Hexo `is_post()` повертає `true`. Головна сторінка, архіви, категорії, теги та окремі сторінки не отримують віджет. Пост, який вказує інший `layout` у своєму front-matter, зіставляється за назвою цього layout замість `post`.
- Контейнер віджета розміщується після першого елемента `<article>` на сторінці. Якщо тема не використовує елемент `<article>`, контейнер додається в кінець тіла сторінки.
- `urlId` встановлюється як шлях до поста, наприклад `/2026/01/15/hello-world/`. Гілка коментарів для поста ідентифікується за цим шляхом, тому одна й та сама гілка завантажується як на локальному сервері попереднього перегляду, так і на розгорнутому сайті. Якщо ви пізніше зміните налаштування `permalink` або `root` у `_config.yml`, шляхи зміняться, і наявні гілки більше не будуть зіставлятися зі своїми постами.

Значення, що вставляються, генеруються один раз під час запуску Hexo, тому код зчитує шлях сторінки в браузері за допомогою `window.location.pathname` замість використання шаблонних змінних, таких як `page.path`.