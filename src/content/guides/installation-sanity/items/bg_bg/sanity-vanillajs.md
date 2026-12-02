Фронтендове, които не използват React, като Astro, Nuxt или сървърно рендерирани шаблони, могат да заредят уиджета чрез FastComments скрипта. Шаблонът, който рендерира публикацията, записва `_id` на документа в атрибут `data-document-id`, а скриптът го предава на уиджета като `urlId`:

[inline-code-attrs-start title = 'Sanity FastComments код'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-document-id="SANITY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-document-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

Ако сте влезли във FastComments, горният фрагмент съдържа вашия tenant ID. В противен случай заменете `demo` с вашия tenant ID.

Заменете `SANITY_DOCUMENT_ID` с шаблонния израз за публикувания `_id` на документа. Например в Astro компонент атрибутът се записва като `data-document-id={post._id}`, а във Vue шаблон като `:data-document-id="post._id"`.

Ако вашият FastComments акаунт е в EU региона, заредете скрипта от `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и добавете `region: 'eu'` към обекта, подаван на `window.FastCommentsUI`.

FastComments също предоставя компонентни библиотеки за други фреймуърци, включително [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) и [Svelte](/guide-lib-svelte.html). С тези библиотеки подавайте `_id` като опцията `urlId` на коментарния уиджет.