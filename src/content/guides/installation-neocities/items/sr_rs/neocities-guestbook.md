Књига гостију је страница са једном нитком коментара коју посетиоци потписују. На Neocities-у то је засебан HTML фајл који садржи FastComments виџет.

1. На Neocities [Dashboard](https://neocities.org/dashboard) страници, кликните `New File`.
2. Унесите `guestbook.html` и кликните `Create`.
3. Пређите мишем преко `guestbook.html` и кликните `Edit`.
4. Замените садржај фајла следећом страницом.
5. Кликните `Save`.

[inline-code-attrs-start title = 'Neocities страница књиге гостију'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Страница је објављена на `/guestbook` на сајту. Повежите је са осталим страницама, на пример са `<a href="/guestbook">Guestbook</a>`.

Код поставља три опције:

- `urlId: 'guestbook'` даје нитки фиксни идентификатор. Уноси остају везани за књигу гостију чак и ако се фајл преименује или премести.
- `defaultSortDirection: 'NF'` приказује најновије уносе прве.
- `showLiveRightAway: true` додаје нове уносе на страницу како их посетиоци потписују. Без тога, нови уноси се задржавају иза дугмета као што је "Show 2 New Comments". Видите [Прикажи уживо коментаре одмах](/guide-customizations-and-configuration.html#show-live-right-away).

Да бисте додали књигу гостију на постојећу страницу, налепите само `<div>` и два `<script>` тега у ту страницу.

Уноси се управљају са странице [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) FastComments контролне табле. Да бисте задржали нове уносе док не буду одобрени, видите [Како функционишу одобрења](/guide-moderation.html#moderation-approvals).

Страница [Modern Guestbook](https://fastcomments.com/modern-guestbook) описује шта књига гостију од FastComments-а пружа и приказује исти код за друге платформе за веб-сајтове.