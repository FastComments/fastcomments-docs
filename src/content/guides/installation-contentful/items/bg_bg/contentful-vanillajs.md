Фронтендове, които рендерират HTML от шаблон или не използват FastComments библиотека за фреймуърк, могат да заредят уиджета с FastComments VanillaJS скрипта. Шаблонът записва `sys.id` на записа в атрибут `data-entry-id` на контейнера на уиджета, а скриптът го предава на уиджета като `urlId`.

Добавете следното към шаблона, който рендерира запис, на позицията, където трябва да се появят коментарите. Заменете `ENTRY_ID` с шаблонния израз, който извежда `sys.id` на записа.

[inline-code-attrs-start title = 'Contentful FastComments код'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-entry-id="ENTRY_ID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id')
        });
    })();
</script>
[inline-code-end]

Ако сте влезли във FastComments, горният фрагмент съдържа вашия tenant ID. В противен случай заменете `demo` с вашия tenant ID.

За акаунти в EU региона заредете скрипта от `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и добавете `region: 'eu'` към конфигурационния обект.

В едностранично приложение, което извлича записи в браузъра с библиотеката `contentful`, подайте `entry.sys.id` директно на `urlId`, вместо да го четете от атрибут.

FastComments също има библиотеки за други фронтенд фреймуърци. Всяка от тях приема опция `urlId`, която приема ID на записа по същия начин:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)