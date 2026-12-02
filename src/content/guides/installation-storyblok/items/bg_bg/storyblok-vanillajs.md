Фронтендове, които рендират HTML от шаблон, или които не използват FastComments библиотека за framework, могат да заредят уиджета със скрипта FastComments VanillaJS. Шаблонът записва `uuid` на историята в атрибут `data-story-uuid` на контейнера на уиджета, а скриптът го предава на уиджета като `urlId`.

Добавете следното към шаблона, който рендира историята, на позицията, където трябва да се появят коментарите. Заменете `STORY_UUID` с шаблонния израз, който извежда `uuid` на историята.

[inline-code-attrs-start title = 'Storyblok FastComments код'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-story-uuid="STORY_UUID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-story-uuid')
        });
    })();
</script>
[inline-code-end]

Ако сте влезли във FastComments, горният фрагмент съдържа вашия tenant ID. В противен случай заменете `demo` с вашия tenant ID.

За акаунти в EU региона заредете скрипта от `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и добавете `region: 'eu'` към конфигурационния обект.

В едностранично приложение, което извлича истории в браузъра, подайте `story.uuid` директно на `urlId`, вместо да го четете от атрибут. `@storyblok/api-client` поддържа актуалните версии на Chrome, Edge, Firefox и Safari.

FastComments разполага също с библиотеки за други frontend frameworks. Всяка от тях приема опция `urlId`, която приема UUID на историята по същия начин:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)