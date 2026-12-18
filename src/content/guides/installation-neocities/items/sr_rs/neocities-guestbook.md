Књига гостију (guestbook) је страница са једном нити коментара коју посећивачи потписују. На Neocities-у то је засебан HTML фајл који садржи FastComments виџет.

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
            defaultSortDirection: 'NF',
            showLiveRightAway: true
        });
    </script>
</body>
</html>
[inline-code-end]

Страница је објављена на `/guestbook` на сајту. Повежите је са осталим страницама, на пример помоћу `<a href="/guestbook">Guestbook</a>`.

Код поставља две опције:

- `defaultSortDirection: 'NF'` приказује најновије уносе прве.
- `showLiveRightAway: true` додаје нове уносе на страницу како их посећивачи потписују. Без тога, нови уноси се држе иза дугмета као што је "Show 2 New Comments". Погледајте [Show Live Comments Right Away](/guide-customizations-and-configuration.html#show-live-right-away).

Да бисте додали књигу гостију на постојећу страницу, налепите само `<div>` и два `<script>` тага у ту страницу.

Уноси се управљају са странице [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) FastComments контролне табле. Да бисте задржали нове уносе док се не одобре, погледајте [How Approvals Work](/guide-moderation.html#moderation-approvals).

Страница [Modern Guestbook](https://fastcomments.com/modern-guestbook) описује шта књига гостију од FastComments-а пружа и приказује исти код за друге платформе за веб-сајтове.