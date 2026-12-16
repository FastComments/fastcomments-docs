Гостьова книга — це сторінка з єдиною гілкою коментарів, яку відвідувачі підписують. На Neocities це окремий HTML-файл, що містить віджет FastComments.

1. На [панелі керування](https://neocities.org/dashboard) Neocities натисніть `New File`.
2. Введіть `guestbook.html` і натисніть `Create`.
3. Наведіть курсор на `guestbook.html` і натисніть `Edit`.
4. Замініть вміст файлу наступною сторінкою.
5. Натисніть `Save`.

[inline-code-attrs-start title = 'Сторінка гостьової книги Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Guestbook</title>
</head>
<body>
    <h1>Guestbook</h1>
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: 'guestbook',
            defaultSortDirection: 'NF',
            showLiveRightAway: true
        });
    </script>
</body>
</html>
[inline-code-end]

Сторінка публікується за адресою `/guestbook` на сайті. Додайте посилання на неї з інших сторінок, наприклад за допомогою `<a href="/guestbook">Guestbook</a>`.

Код встановлює три опції:

- `urlId: 'guestbook'` надає гілці фіксований ідентифікатор. Записи залишаться прив'язаними до гостьової книги, якщо файл буде перейменовано або переміщено.
- `defaultSortDirection: 'NF'` показує найновіші записи першими.
- `showLiveRightAway: true` додає нові записи на сторінку одразу, коли відвідувачі підписуються. Без цього нові записи приховуються за кнопкою на кшталт "Show 2 New Comments". Дивіться [Показувати нові коментарі одразу](/guide-customizations-and-configuration.html#show-live-right-away).

Щоб додати гостьову книгу на наявну сторінку, вставте лише `<div>` і два теги `<script>` на цю сторінку.

Записами керують зі сторінки [Модерація коментарів](https://fastcomments.com/auth/my-account/moderate-comments) панелі керування FastComments. Щоб утримувати нові записи до їх схвалення, дивіться [Як працює схвалення](/guide-moderation.html#moderation-approvals).

Сторінка [Сучасна гостьова книга](https://fastcomments.com/modern-guestbook) описує, що надає гостьова книга FastComments, і показує той самий код для інших платформ сайтів.