Вставьте следующий код в файл в том месте, где должен располагаться блок комментариев, например непосредственно перед закрывающим тегом `</body>`:

[inline-code-attrs-start title = 'Код FastComments для Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

Когда вы вошли в FastComments, сниппет содержит ваш tenant ID вместо `demo`. Если по-прежнему отображается `tenantId: 'demo'`, войдите в систему и перезагрузите эту страницу или замените `demo` на ваш tenant ID.

`<div>` — это контейнер, в который рендерится виджет. Чтобы разместить блок комментариев в другом месте страницы, переместите `<div>` и оставьте два тега `<script>` после него.