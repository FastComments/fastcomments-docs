Фронтендови који не користе React, као што су Astro, Nuxt или серверски рендеровани шаблони, могу учитати виџет помоћу FastComments скрипте. Шаблон који рендерује пост уписује `_id` документа у атрибут `data-document-id`, а скрипта га прослеђује виџету као `urlId`:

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

Ако сте пријављени на FastComments, горњи исечак садржи ваш ID станара (tenant ID). У супротном, замените `demo` својим tenant ID-ом.

Замените `SANITY_DOCUMENT_ID` шаблонским изразом за објављени `_id` документа. На пример, у Astro компоненти атрибут се пише као `data-document-id={post._id}`, а у Vue шаблону као `:data-document-id="post._id"`.

Ако је ваш FastComments налог у EU региону, учитајте скрипту са `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и додајте `region: 'eu'` у објекат који се прослеђује функцији `window.FastCommentsUI`.

FastComments такође нуди библиотеке компоненти за друге фрејмворке, укључујући [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) и [Svelte](/guide-lib-svelte.html). Са овим библиотекама, проследите `_id` као опцију `urlId` виџета за коментаре.