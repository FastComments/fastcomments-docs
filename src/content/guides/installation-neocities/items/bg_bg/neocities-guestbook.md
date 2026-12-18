Гостбукът (книга за гости) е страница с една нишка за коментари, която посетителите подписват. В Neocities това е отделен HTML файл, който съдържа уиджета на FastComments.

1. В [Дашборда](https://neocities.org/dashboard) на Neocities кликнете `New File`.
2. Въведете `guestbook.html` и кликнете `Create`.
3. Задръжте курсора върху `guestbook.html` и кликнете `Edit`.
4. Заменете съдържанието на файла със следната страница.
5. Кликнете `Save`.

[inline-code-attrs-start title = 'Страница с гостбук за Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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
            defaultSortDirection: 'NF',
            showLiveRightAway: true
        });
    </script>
</body>
</html>
[inline-code-end]

Страницата се публикува на `/guestbook` в сайта. Поставете връзка към нея от другите страници, например с `<a href="/guestbook">Guestbook</a>`.

Кодът задава две опции:

- `defaultSortDirection: 'NF'` показва най-новите записи първо.
- `showLiveRightAway: true` добавя новите записи към страницата, докато посетителите подписват. Без нея новите записи се задържат зад бутон като „Show 2 New Comments“. Вижте [Показване на живите коментари веднага](/guide-customizations-and-configuration.html#show-live-right-away).

За да добавите гостбука към съществуваща страница, поставете само `<div>` елемента и двата `<script>` тага в тази страница.

Записите се управляват от страницата [Модериране на коментари](https://fastcomments.com/auth/my-account/moderate-comments) в дашборда на FastComments. За да задържате нови записи, докато бъдат одобрени, вижте [Как работят одобренията](/guide-moderation.html#moderation-approvals).

Страницата [Модерен гостбук](https://fastcomments.com/modern-guestbook) описва какво предоставя гостбукът на FastComments и показва същия код за други платформи за уебсайтове.