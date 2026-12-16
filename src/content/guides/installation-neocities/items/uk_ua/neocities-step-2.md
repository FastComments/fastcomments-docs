Вставте наступний код у файл у тому місці, де має бути розділ коментарів, наприклад безпосередньо перед закриваючим тегом `</body>`:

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

Коли ви увійшли до FastComments, фрагмент містить ваш ідентифікатор орендаря замість `demo`. Якщо він досі показує `tenantId: 'demo'`, увійдіть і перезавантажте цю сторінку, або замініть `demo` на ваш ідентифікатор орендаря.

`<div>` — це контейнер, у який рендериться віджет. Щоб розмістити розділ коментарів в іншому місці сторінки, перемістіть `<div>` і залиште два теги `<script>` після нього.