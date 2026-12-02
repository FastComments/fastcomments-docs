Фронтенди, що не використовують React, як-от Astro, Nuxt або шаблони з рендерингом на сервері, можуть завантажити віджет за допомогою скрипту FastComments. Шаблон, що рендерить публікацію, записує `_id` документа в атрибут `data-document-id`, а скрипт передає його віджету як `urlId`:

[inline-code-attrs-start title = 'Код FastComments для Sanity'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Якщо ви увійшли до FastComments, наведений вище фрагмент містить ваш ID орендаря. В іншому випадку замініть `demo` на ваш ID орендаря.

Замініть `SANITY_DOCUMENT_ID` на шаблонний вираз для опублікованого `_id` документа. Наприклад, у компоненті Astro атрибут записується як `data-document-id={post._id}`, а у шаблоні Vue — як `:data-document-id="post._id"`.

Якщо ваш обліковий запис FastComments знаходиться в регіоні ЄС, завантажуйте скрипт з `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` і додайте `region: 'eu'` до об'єкта, що передається у `window.FastCommentsUI`.

FastComments також надає бібліотеки компонентів для інших фреймворків, зокрема [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) та [Svelte](/guide-lib-svelte.html). З цими бібліотеками передавайте `_id` як опцію `urlId` віджета коментарів.