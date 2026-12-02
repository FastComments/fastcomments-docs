Фронтенды, которые рендерят HTML из шаблона или не используют библиотеку FastComments для фреймворков, могут загрузить виджет с помощью скрипта FastComments VanillaJS. Шаблон записывает `sys.id` записи в атрибут `data-entry-id` контейнера виджета, а скрипт передает его в виджет как `urlId`.

Добавьте следующее в шаблон, который рендерит запись, в позицию, где должны появляться комментарии. Замените `ENTRY_ID` на выражение шаблона, которое выводит `sys.id` записи.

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

Если вы вошли в FastComments, приведенный выше фрагмент содержит ваш tenant ID. В противном случае замените `demo` на ваш tenant ID.

Для аккаунтов в регионе EU загружайте скрипт с `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и добавьте `region: 'eu'` в объект конфигурации.

В одностраничном приложении, которое получает записи в браузере с помощью библиотеки `contentful`, передавайте `entry.sys.id` напрямую в `urlId` вместо чтения из атрибута.

У FastComments также есть библиотеки для других фронтенд-фреймворков. Каждая из них принимает опцию `urlId`, которая принимает ID записи таким же образом:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)