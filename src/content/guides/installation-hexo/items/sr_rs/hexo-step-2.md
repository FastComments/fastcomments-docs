Копирајте следећи код у `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Hexo FastComments скрипта'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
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

Ако сте пријављени на FastComments, горњи исечак садржи ваш ID закупца (tenant ID). У супротном, замените `demo` својим ID-јем закупца.

Скрипта се понаша на следећи начин:

- `hexo.extend.injector.register` убацује HTML пре затварајуће `</body>` ознаке сваке генерисане странице.
- Трећи аргумент, `post`, ограничава убацивање на странице објава, односно на странице за које је Hexo помоћна функција `is_post()` `true`. Почетна, архивске, категоријске, ознаке и самосталне странице не добијају виџет. Објава која у свом front-matter-у постави другачији `layout` упарује се по том називу распореда уместо по `post`.
- Контејнер виџета се поставља након првог `<article>` елемента на страници. Ако тема не користи `<article>` елемент, контејнер се додаје на крај тела странице.
- `urlId` је постављен на путању објаве, на пример `/2026/01/15/hello-world/`. Нит коментара за објаву се идентификује овом путањом, тако да се иста нит учитава и на локалном серверу за преглед и на објављеном сајту. Ако касније промените подешавања `permalink` или `root` у `_config.yml`, путање се мењају и постојеће нити више нису упарене са својим објавама.

Убацујене вредности се генеришу једном при покретању Hexo-а, тако да код чита путању странице у прегледачу помоћу `window.location.pathname` уместо да користи променљиве шаблона као што је `page.path`.