Фронтенди, які рендерять HTML із шаблону або не використовують бібліотеку FastComments для фреймворків, можуть завантажити віджет за допомогою скрипту FastComments VanillaJS. Шаблон записує `uuid` історії в атрибут `data-story-uuid` на контейнері віджета, а скрипт передає його віджету як `urlId`.

Додайте наступне до шаблону, який рендерить історію, у позиції, де мають з'являтися коментарі. Замініть `STORY_UUID` на шаблонний вираз, який виводить `uuid` історії.

[inline-code-attrs-start title = 'Код FastComments для Storyblok'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Якщо ви увійшли до FastComments, наведений вище фрагмент містить ваш ID орендаря. В іншому випадку замініть `demo` на ваш ID орендаря.

Для акаунтів у регіоні ЄС завантажуйте скрипт з `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` і додайте `region: 'eu'` до об'єкта конфігурації.

В односторінковому застосунку, який отримує історії в браузері, передавайте `story.uuid` безпосередньо до `urlId` замість читання з атрибута. `@storyblok/api-client` підтримує актуальні версії Chrome, Edge, Firefox та Safari.

FastComments також має бібліотеки для інших фронтенд-фреймворків. Кожна з них приймає опцію `urlId`, яка приймає UUID історії таким самим чином:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)