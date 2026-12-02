Фронтенди, які рендерять HTML із шаблону або не використовують бібліотеку FastComments для фреймворків, можуть завантажити віджет за допомогою скрипту FastComments VanillaJS. Шаблон записує `sys.id` запису в атрибут `data-entry-id` контейнера віджета, а скрипт передає його віджету як `urlId`.

Додайте наступне до шаблону, який рендерить запис, у позиції, де мають з'являтися коментарі. Замініть `ENTRY_ID` на шаблонний вираз, який виводить `sys.id` запису.

[inline-code-attrs-start title = 'Код FastComments для Contentful'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Якщо ви увійшли до FastComments, наведений вище фрагмент містить ваш ID орендаря. В іншому випадку замініть `demo` на ваш ID орендаря.

Для акаунтів у регіоні ЄС завантажуйте скрипт із `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` і додайте `region: 'eu'` до об'єкта конфігурації.

В односторінковому застосунку, який отримує записи в браузері за допомогою бібліотеки `contentful`, передавайте `entry.sys.id` безпосередньо до `urlId` замість читання його з атрибута.

FastComments також має бібліотеки для інших фронтенд-фреймворків. Кожна з них приймає опцію `urlId`, яка приймає ID запису так само:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)