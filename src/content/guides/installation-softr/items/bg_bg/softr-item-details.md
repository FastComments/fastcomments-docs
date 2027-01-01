Тези стъпки се отнасят за Softr Classic приложения.

Блокът Item Details показва всеки запис на една и съща страница. Записът се избира чрез URL адреса, например `https://yourapp.softr.app/item-details?recordId=XXXXX`. Един блок Custom Code на тази страница обслужва всички записи, а кодът използва идентификатора на записа, за да определи нишката с коментари.

1. Отворете страницата, която съдържа блока Item Details, в Softr Studio.
2. Добавете блок под блока Item Details и изберете `Static`, след това `Custom code`.
3. Отворете настройките на блока и поставете следния код:

[inline-code-attrs-start title = 'Код за FastComments за Item Details в Softr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // SEO URL адресите на Softr завършват с /r/ последвано от идентификатора на записа.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // Без запис няма нишка за показване.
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

Заменете `demo` с вашия tenant ID, който е показан на [страницата с акаунт кода](https://fastcomments.com/auth/my-account/get-acct-code).

Публикувайте приложението и след това отворете два записа от вашия списък. Всеки запис има собствена нишка с коментари.

#### URL адреси на записи

Softr документира две форми на URL адрес за запис: параметъра на заявката `recordId` и SEO формата `https://yourdomain.com/page-name/SEO-slug/r/recordID`. Кодът прочита идентификатора на записа от която и да е от двете форми.

Ако URL адресът не съдържа идентификатор на запис, кодът не визуализира уиджета.

#### Използване на няколко страници Item Details

Нишката се идентифицира по идентификатора на записа, а не по страницата. Ако две страници Item Details показват един и същ запис, и двете показват едни и същи коментари. За да разделите нишките, променете префикса `softr-record-` на една от страниците. Вижте [URL ID](/guide-customizations-and-configuration.html#url-id) за подробности.