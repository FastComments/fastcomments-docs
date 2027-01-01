Эти шаги относятся к приложениям Softr Classic.

Блок Item Details отображает каждую запись на одной странице. Запись выбирается по URL, например `https://yourapp.softr.app/item-details?recordId=XXXXX`. Один блок Custom Code на этой странице обслуживает все записи, а код использует ID записи для идентификации ветки комментариев.

1. Откройте страницу, содержащую блок Item Details, в Softr Studio.
2. Добавьте блок под блоком Item Details и выберите `Static`, затем `Custom code`.
3. Откройте настройки блока и вставьте следующий код:

[inline-code-attrs-start title = 'Код FastComments для Softr Item Details'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // SEO-URL Softr заканчиваются на /r/, за которым следует ID записи.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // Без записи нет ветки для отображения.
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

Замените `demo` на ваш tenant ID, который отображается на [странице кода аккаунта](https://fastcomments.com/auth/my-account/get-acct-code).

Опубликуйте приложение, затем откройте две записи из вашего списка. У каждой записи будет своя ветка комментариев.

#### URL записей

Softr документирует две формы URL для записи: параметр запроса `recordId` и SEO-форму `https://yourdomain.com/page-name/SEO-slug/r/recordID`. Код считывает ID записи из любой из этих форм.

Если URL не содержит ID записи, код не отображает виджет.

#### Использование нескольких страниц Item Details

Ветка идентифицируется по ID записи, а не по странице. Если две страницы Item Details отображают одну и ту же запись, обе показывают одни и те же комментарии. Чтобы разделить ветки, измените префикс `softr-record-` на одной из страниц. Подробности см. в разделе [URL ID](/guide-customizations-and-configuration.html#url-id).