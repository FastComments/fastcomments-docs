Фронтенды, не использующие React, такие как Astro, Nuxt или серверные шаблоны, могут загружать виджет с помощью скрипта FastComments. Шаблон, который рендерит запись, записывает `documentId` записи в атрибут `data-entry-id`, а скрипт передает его в виджет как `urlId`:

[inline-code-attrs-start title = 'Код FastComments для Strapi'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-entry-id="ENTRY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

Если вы вошли в FastComments, приведенный выше фрагмент содержит ваш tenant ID. В противном случае замените `demo` на ваш tenant ID.

Замените `ENTRY_DOCUMENT_ID` на шаблонное выражение для `documentId` записи. Например, в компоненте Astro атрибут записывается как `data-entry-id={article.documentId}`, а в шаблоне Vue — как `:data-entry-id="article.documentId"`.

Если ваш аккаунт FastComments находится в регионе ЕС, загружайте скрипт с `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и добавьте `region: 'eu'` в объект, передаваемый в `window.FastCommentsUI`.

FastComments также предоставляет библиотеки компонентов для других фреймворков, включая [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) и [Svelte](/guide-lib-svelte.html). С этими библиотеками передавайте `documentId` как опцию `urlId` виджета комментариев.