Фронтендови који не користе React, као што су Astro, Nuxt или серверски рендеровани шаблони, могу учитати виџет помоћу FastComments скрипте. Шаблон који рендерује унос уписује `documentId` уноса у атрибут `data-entry-id`, а скрипта га прослеђује виџету као `urlId`:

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

Ако сте пријављени на FastComments, горњи исечак садржи ваш ID станара (tenant ID). У супротном, замените `demo` својим ID-ом станара.

Замените `ENTRY_DOCUMENT_ID` шаблонским изразом за `documentId` уноса. На пример, у Astro компоненти атрибут се уписује као `data-entry-id={article.documentId}`, а у Vue шаблону као `:data-entry-id="article.documentId"`.

Ако је ваш FastComments налог у EU региону, учитајте скрипту са `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и додајте `region: 'eu'` у објекат који се прослеђује функцији `window.FastCommentsUI`.

FastComments такође нуди библиотеке компоненти за друге фрејмворке, укључујући [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) и [Svelte](/guide-lib-svelte.html). Са овим библиотекама, проследите `documentId` као опцију `urlId` виџета за коментаре.