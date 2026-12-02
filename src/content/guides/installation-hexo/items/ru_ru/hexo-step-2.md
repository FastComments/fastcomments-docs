Скопируйте следующий код в `scripts/fastcomments.js`:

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

Если вы вошли в FastComments, приведённый выше фрагмент содержит ваш tenant ID. В противном случае замените `demo` на ваш tenant ID.

Скрипт работает следующим образом:

- `hexo.extend.injector.register` вставляет HTML перед закрывающим тегом `</body>` каждой сгенерированной страницы.
- Третий аргумент, `post`, ограничивает вставку страницами постов — это страницы, для которых хелпер `is_post()` в Hexo возвращает `true`. Главная страница, архив, категории, теги и отдельные страницы не получают виджет. Пост, у которого в front-matter указан другой `layout`, сопоставляется по имени этого layout вместо `post`.
- Контейнер виджета размещается после первого элемента `<article>` на странице. Если тема не использует элемент `<article>`, контейнер добавляется в конец тела страницы.
- `urlId` устанавливается равным пути поста, например `/2026/01/15/hello-world/`. Ветка комментариев поста идентифицируется по этому пути, поэтому одна и та же ветка загружается как на локальном сервере предпросмотра, так и на развёрнутом сайте. Если позже вы измените настройки `permalink` или `root` в `_config.yml`, пути изменятся, и существующие ветки больше не будут сопоставляться со своими постами.

Вставляемые значения генерируются один раз при запуске Hexo, поэтому код читает путь страницы в браузере через `window.location.pathname` вместо использования шаблонных переменных, таких как `page.path`.