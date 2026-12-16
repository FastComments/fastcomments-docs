Той самий код можна вставити без змін на кожну сторінку, де потрібні коментарі. Кожна сторінка отримує власну гілку коментарів, яка ідентифікується за адресою сторінки.

Neocities віддає HTML-файл без розширення `.html` і перенаправляє `/about.html` на `/about`. Тому сторінка має одну адресу та одну гілку.

Neocities не має шаблонів сторінок, тому код додається до кожного HTML-файлу окремо. Сайт, зібраний за допомогою генератора статичних сайтів і завантажений на Neocities, може розмістити код один раз у файлі макета генератора.

## Збереження гілки при перейменуванні файлу

Перейменування або переміщення файлу змінює адресу сторінки. Тоді сторінка показує нову, порожню гілку, а наявні коментарі залишаються прив'язаними до старої адреси.

Щоб коментарі залишалися прив'язаними до сторінки незалежно від імені її файлу, задайте фіксований `urlId`:

[inline-code-attrs-start title = 'Код FastComments для Neocities з фіксованим urlId'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

Використовуйте різний `urlId` на кожній сторінці. Сторінки з однаковим `urlId` показують одну й ту саму гілку. Дивіться [Як коментарі прив'язуються до сторінок і статей](/guide-customizations-and-configuration.html#url-id) для деталей.