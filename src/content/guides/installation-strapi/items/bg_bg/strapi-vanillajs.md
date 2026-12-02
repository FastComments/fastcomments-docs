Фронтендове, които не използват React, като Astro, Nuxt или сървърно-рендерирани шаблони, могат да заредят уиджета чрез FastComments скрипта. Шаблонът, който рендира записа, записва `documentId` на записа в атрибут `data-entry-id`, а скриптът го предава на уиджета като `urlId`:

[inline-code-attrs-start title = 'Strapi FastComments код'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Ако сте влезли във FastComments, горният фрагмент съдържа вашия tenant ID. В противен случай заменете `demo` с вашия tenant ID.

Заменете `ENTRY_DOCUMENT_ID` с шаблонния израз за `documentId` на записа. Например в Astro компонент атрибутът се записва като `data-entry-id={article.documentId}`, а във Vue шаблон като `:data-entry-id="article.documentId"`.

Ако вашият FastComments акаунт е в EU региона, заредете скрипта от `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и добавете `region: 'eu'` към обекта, подаван на `window.FastCommentsUI`.

FastComments също предоставя компонентни библиотеки за други фреймуърци, включително [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) и [Svelte](/guide-lib-svelte.html). С тези библиотеки подавайте `documentId` като опцията `urlId` на коментарния уиджет.