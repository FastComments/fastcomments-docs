Копирайте следния код в `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Hexo FastComments скрипт'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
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

Ако сте влезли в FastComments, горният фрагмент съдържа вашия tenant ID. В противен случай заменете `demo` с вашия tenant ID.

Скриптът се държа по следния начин:

- `hexo.extend.injector.register` вмъква HTML кода преди затварящия таг `</body>` на всяка генерирана страница.
- Третият аргумент, `post`, ограничава вмъкването само до страниците на публикациите, тоест страниците, за които помощната функция `is_post()` на Hexo връща `true`. Началната страница, архивите, категориите, етикетите и самостоятелните страници не получават уиджета. Публикация, която задава различен `layout` във front-matter частта си, се съпоставя по името на този layout вместо по `post`.
- Контейнерът на уиджета се поставя след първия елемент `<article>` на страницата. Ако темата не използва елемент `<article>`, контейнерът се добавя в края на тялото на страницата.
- `urlId` се задава като пътя на публикацията, например `/2026/01/15/hello-world/`. Нишката с коментари за дадена публикация се идентифицира по този път, така че същата нишка се зарежда както на локалния сървър за преглед, така и на публикувания сайт. Ако по-късно промените настройките `permalink` или `root` в `_config.yml`, пътищата ще се променят и съществуващите нишки вече няма да се съпоставят с публикациите си.

Вмъкнатите стойности се генерират веднъж при стартиране на Hexo, затова кодът прочита пътя на страницата в браузъра чрез `window.location.pathname`, вместо да използва шаблонни променливи като `page.path`.