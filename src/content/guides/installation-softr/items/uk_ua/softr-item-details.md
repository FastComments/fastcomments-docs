Ці кроки стосуються застосунків Softr Classic.

Блок Item Details відображає кожен запис на одній сторінці. Запис обирається за URL, наприклад `https://yourapp.softr.app/item-details?recordId=XXXXX`. Один блок Custom Code на цій сторінці обслуговує всі записи, а код використовує ID запису для визначення гілки коментарів.

1. Відкрийте сторінку, що містить блок Item Details, у Softr Studio.
2. Додайте блок під блоком Item Details і виберіть `Static`, а потім `Custom code`.
3. Відкрийте налаштування блоку та вставте наступний код:

[inline-code-attrs-start title = 'Код FastComments для Item Details у Softr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // SEO-URL Softr закінчуються на /r/, за яким слідує ID запису.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // Без запису немає гілки для показу.
        if (!recordId) {
            return;
        }

        window.fcConfigs = [{
            tenantId: 'demo',
            urlId: 'softr-record-' + recordId,
            url: window.location.href,
            pageTitle: document.title
        }];
    })();
</script>
[inline-code-end]

Замініть `demo` на ваш tenant ID, який показано на [сторінці коду акаунта](https://fastcomments.com/auth/my-account/get-acct-code).

Опублікуйте застосунок, а потім відкрийте два записи зі списку. Кожен запис матиме власну гілку коментарів.

#### URL записів

Softr описує дві форми URL для запису: параметр запиту `recordId` та SEO-форму `https://yourdomain.com/page-name/SEO-slug/r/recordID`. Код зчитує ID запису з будь-якої з цих форм.

Якщо URL не містить ID запису, код не відображає віджет.

#### Використання кількох сторінок Item Details

Гілка визначається за ID запису, а не за сторінкою. Якщо дві сторінки Item Details показують той самий запис, обидві відображатимуть ті самі коментарі. Щоб розділити гілки, змініть префікс `softr-record-` на одній зі сторінок. Дивіться деталі в [URL ID](/guide-customizations-and-configuration.html#url-id).