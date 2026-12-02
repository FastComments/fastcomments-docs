Отворете шаблона на записа и добавете следния код на мястото, където трябва да се показват коментарите, обикновено след тялото на записа.

[inline-code-attrs-start title = 'Фрагмент за шаблона на запис в Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Заменете `demo` с вашия tenant ID, който е показан в [код фрагмента във вашия FastComments акаунт](https://fastcomments.com/auth/my-account/get-acct-code).

Ако шаблонът наследява лейаут чрез `{% extends %}`, поставете кода вътре в `{% block %}`, който извежда съдържанието на страницата. Twig не позволява на шаблон, който наследява друг шаблон, да извежда съдържание извън блоковете.

Фрагментът използва следните свойства на записа:

- `entry.id`: ID на елемента на записа. Използва се като [urlId](/guide-customizations-and-configuration.html#url-id), така че нишката остава свързана със записа, когато неговият slug или `Entry URI Format` на секцията се променят.
- `entry.url`: пълният URL на записа. FastComments го използва за линк към записа от имейли за известяване и страницата за модериране.
- `entry.title`: заглавието на записа, съхранява се заедно с нишката за използване в инструментите за модериране.

Филтърът `e('js')` екранира стойностите, така че кавички в заглавие или URL да не прекъсват JavaScript низа.

Запазете шаблона и заредете запис от секцията. Уиджетът за коментари се появява на мястото, където е добавен кодът.