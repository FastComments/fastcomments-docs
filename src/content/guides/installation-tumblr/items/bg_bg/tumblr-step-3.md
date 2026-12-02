В HTML темата намерете затварящия таг `{/block:Posts}`. Tumblr изобразява всичко между `{block:Posts}` и `{/block:Posts}` по веднъж за всяка публикация. Поставете следния код директно преди `{/block:Posts}`:

[inline-code-attrs-start title = 'Tumblr FastComments код'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

Когато сте влезли в FastComments, фрагментът съдържа вашия tenant ID вместо `demo`. Ако все още показва `tenantId: 'demo'`, влезте в акаунта си и презаредете тази страница, или заменете `demo` с вашия tenant ID.

За да проверите резултата, щракнете върху `Update Preview`. Когато приключите, щракнете върху стрелката назад, а след това върху `Save`.

Кодът работи по следния начин:

- `{block:PermalinkPage}` изобразява съдържанието си само на страниците с пермалинкове на публикации, така че уиджетът не се добавя към страници, които показват няколко публикации.
- `{PostID}` е числовият идентификатор на публикацията и се използва като `urlId`. Нишката с коментари остава свързана с публикацията, дори ако нейният пермалинк се промени.
- `{JSPermalink}` извежда пермалинка на публикацията като JavaScript низ, включително кавичките. Той се съхранява като връзка към публикацията в известията и инструментите за модерация.

За да позиционирате уиджета на друго място на страницата с пермалинка, преместете кода на друга позиция вътре в блока `{block:Posts}`.