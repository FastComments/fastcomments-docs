В HTML темы найдите закрывающий тег `{/block:Posts}`. Tumblr отображает всё, что находится между `{block:Posts}` и `{/block:Posts}`, один раз для каждого поста. Вставьте следующий код непосредственно перед `{/block:Posts}`:

[inline-code-attrs-start title = 'Код FastComments для Tumblr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

Когда вы вошли в FastComments, сниппет содержит ваш ID арендатора вместо `demo`. Если по-прежнему отображается `tenantId: 'demo'`, войдите в систему и перезагрузите эту страницу или замените `demo` на ваш ID арендатора.

Чтобы проверить результат, нажмите `Update Preview`. Когда закончите, нажмите стрелку назад, а затем `Save`.

Код работает следующим образом:

- `{block:PermalinkPage}` отображает своё содержимое только на страницах постоянных ссылок постов, поэтому виджет не добавляется на страницы со списком нескольких постов.
- `{PostID}` — это числовой ID поста, который используется как `urlId`. Ветка комментариев остаётся привязанной к посту, даже если его постоянная ссылка изменится.
- `{JSPermalink}` выводит постоянную ссылку поста в виде JavaScript-строки, включая кавычки. Она сохраняется как ссылка на пост в уведомлениях и инструментах модерации.

Чтобы разместить виджет в другом месте страницы постоянной ссылки, переместите код в другое место внутри блока `{block:Posts}`.