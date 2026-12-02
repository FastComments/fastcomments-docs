У HTML темі знайдіть тег, що закриває блок: `{/block:Posts}`. Tumblr відображає все між `{block:Posts}` та `{/block:Posts}` один раз для кожного допису. Вставте наступний код безпосередньо перед `{/block:Posts}`:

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

Коли ви увійшли до FastComments, фрагмент містить ваш ідентифікатор орендаря замість `demo`. Якщо він досі показує `tenantId: 'demo'`, увійдіть і перезавантажте цю сторінку, або замініть `demo` на ваш ідентифікатор орендаря.

Щоб перевірити результат, натисніть `Update Preview`. Коли завершите, натисніть стрілку назад, а потім `Save`.

Код працює так:

- `{block:PermalinkPage}` відображає свій вміст лише на сторінках постійних посилань дописів, тому віджет не додається до сторінок зі списком кількох дописів.
- `{PostID}` — це числовий ідентифікатор допису, який використовується як `urlId`. Гілка коментарів залишається прив'язаною до допису, навіть якщо його постійне посилання зміниться.
- `{JSPermalink}` виводить постійне посилання допису як рядок JavaScript, включно з лапками. Воно зберігається як посилання на допис у сповіщеннях та інструментах модерації.

Щоб розмістити віджет в іншому місці на сторінці постійного посилання, перемістіть код в іншу позицію всередині блоку `{block:Posts}`.