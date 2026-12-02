Отворите шаблон уноса и додајте следећи код на место где треба да се појаве коментари, обично након тела уноса.

[inline-code-attrs-start title = 'Исечак шаблона уноса за Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ entry.id }}',
        url: '{{ entry.url|e('js') }}',
        pageTitle: '{{ entry.title|e('js') }}'
    });
</script>
[inline-code-end]

Замените `demo` са вашим ID-јем станара (tenant ID), који је приказан у [исечку кода у вашем FastComments налогу](https://fastcomments.com/auth/my-account/get-acct-code).

Ако шаблон наслеђује распоред помоћу `{% extends %}`, поставите код унутар `{% block %}` блока који приказује садржај странице. Twig не дозвољава да шаблон који наслеђује други шаблон приказује садржај изван блокова.

Исечак користи следећа својства уноса:

- `entry.id`: ID елемента уноса. Користи се као [urlId](/guide-customizations-and-configuration.html#url-id), тако да нит остаје везана за унос када се промени његов slug или `Entry URI Format` секције.
- `entry.url`: пун URL уноса. FastComments га користи за повезивање са уносом из и-мејлова са обавештењима и странице за модерацију.
- `entry.title`: наслов уноса, који се чува са нит ради употребе у алаткама за модерацију.

Филтер `e('js')` ескапује вредности тако да наводници у наслову или URL-у не покваре JavaScript стринг.

Сачувајте шаблон и учитајте унос из секције. Виџет за коментаре појавиће се на месту где је код додат.