Гостевая книга — это страница с единственной веткой комментариев, которую подписывают посетители. На Neocities это отдельный HTML-файл, содержащий виджет FastComments.

1. На [панели управления](https://neocities.org/dashboard) Neocities нажмите `New File`.
2. Введите `guestbook.html` и нажмите `Create`.
3. Наведите курсор на `guestbook.html` и нажмите `Edit`.
4. Замените содержимое файла следующей страницей.
5. Нажмите `Save`.

[inline-code-attrs-start title = 'Страница гостевой книги Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Страница публикуется по адресу `/guestbook` на сайте. Добавьте ссылку на неё с других страниц, например с помощью `<a href="/guestbook">Guestbook</a>`.

Код задаёт три параметра:

- `urlId: 'guestbook'` присваивает ветке фиксированный идентификатор. Записи останутся привязанными к гостевой книге, даже если файл будет переименован или перемещён.
- `defaultSortDirection: 'NF'` отображает сначала самые новые записи.
- `showLiveRightAway: true` добавляет новые записи на страницу сразу, как только посетители их оставляют. Без этого новые записи скрываются за кнопкой вроде «Show 2 New Comments». См. [Показывать новые комментарии сразу](/guide-customizations-and-configuration.html#show-live-right-away).

Чтобы добавить гостевую книгу на существующую страницу, вставьте в неё только `<div>` и два тега `<script>`.

Записями можно управлять со страницы [Модерация комментариев](https://fastcomments.com/auth/my-account/moderate-comments) панели управления FastComments. Чтобы скрывать новые записи до их одобрения, см. [Как работает одобрение](/guide-moderation.html#moderation-approvals).

На странице [Современная гостевая книга](https://fastcomments.com/modern-guestbook) описано, что предоставляет гостевая книга FastComments, и приведён тот же код для других платформ.