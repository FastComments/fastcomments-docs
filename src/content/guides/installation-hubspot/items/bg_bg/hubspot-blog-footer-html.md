Разделът `Templates` в настройките на блога съдържа секциите `Header HTML` и `Footer HTML`. HubSpot извежда Footer HTML чрез HubL променливата `standard_footer_includes`, която шаблоните за страници и блогове са задължени да поставят преди затварящия таг `</body>`. Код, добавен там, се изпълнява във всяка публикация, без да се редактира шаблонът на блог публикацията.

1. В акаунта си в HubSpot щракнете върху иконата за настройки в горната навигационна лента.
2. В лявата странична лента отидете на `Content` > `Blog`.
3. Ако акаунтът има повече от един блог, изберете блога от падащото меню `Current view`.
4. Щракнете върху раздела `Templates`.
5. Изберете `Use custom header/footer HTML for blog posts`. Без тази опция Footer HTML се прилага и към страницата със списъка на блога, която тогава би показала собствена нишка с коментари.
6. Поставете кода по-долу в footer HTML за блог публикации.
7. Щракнете върху `Save` в долния ляв ъгъл.

[inline-code-attrs-start title = 'HTML снипет за footer на HubSpot блог'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // Уиджетът се вмъква след първия елемент, съответстващ на този селектор.
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

Заменете `demo` с вашия tenant ID, който е показан в [код снипета във вашия FastComments акаунт](https://fastcomments.com/auth/my-account/get-acct-code).

Скриптът поставя уиджета след първия елемент `<article>` на страницата. Ако шаблонът на вашата блог публикация не обгръща публикацията в елемент `<article>`, задайте `afterSelector` на CSS селектор, който съответства на елемента, след който трябва да следват коментарите, например контейнера със съдържанието на публикацията. Ако никой елемент не съответства, уиджетът се добавя в края на елемента `<main>`, или в края на страницата, когато няма елемент `<main>`.

Ако на страницата вече съществува елемент с ID `fastcomments-widget`, скриптът изобразява уиджета в този елемент вместо това.

`urlId` е зададен на пътя на страницата, така че всяка публикация има собствена нишка с коментари, а query параметрите или различен домейн не създават отделна нишка. Промяната на URL slug на публикация променя нейния път, което стартира нова, празна нишка за тази публикация. Методът с [кодирания шаблон за блог публикации](#hubspot-blog-post-template) идентифицира нишките по ID на публикацията вместо това.