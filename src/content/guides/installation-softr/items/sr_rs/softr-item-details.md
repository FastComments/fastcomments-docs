Ови кораци важе за Softr Classic апликације.

Item Details блок приказује сваки запис на истој страници. Запис се бира преко URL адресе, на пример `https://yourapp.softr.app/item-details?recordId=XXXXX`. Један Custom Code блок на тој страници опслужује све записе, а код користи ID записа да идентификује нит коментара.

1. Отворите страницу која садржи Item Details блок у Softr Studio.
2. Додајте блок испод Item Details блока и изаберите `Static`, па `Custom code`.
3. Отворите подешавања блока и налепите следећи код:

[inline-code-attrs-start title = 'FastComments код за Softr Item Details'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Softr SEO URL адресе се завршавају са /r/ након чега следи ID записа.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // Без записа нема нити за приказивање.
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

Замените `demo` са вашим tenant ID-јем, који је приказан на [страници кода налога](https://fastcomments.com/auth/my-account/get-acct-code).

Објавите апликацију, а затим отворите два записа са ваше листе. Сваки запис има своју нит коментара.

#### URL адресе записа

Softr документује два облика URL адресе за запис: query параметар `recordId` и SEO облик `https://yourdomain.com/page-name/SEO-slug/r/recordID`. Код чита ID записа из било ког од та два облика.

Ако URL не садржи ID записа, код не приказује виџет.

#### Коришћење више Item Details страница

Нит се идентификује помоћу ID записа, а не странице. Ако две Item Details странице приказују исти запис, обе приказују исте коментаре. Да бисте одвојили нити, промените префикс `softr-record-` на једној од страница. Погледајте [URL ID](/guide-customizations-and-configuration.html#url-id) за детаље.