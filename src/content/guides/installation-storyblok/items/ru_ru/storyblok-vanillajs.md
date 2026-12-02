Фронтенды, которые рендерят HTML из шаблона или не используют библиотеку FastComments для фреймворков, могут загрузить виджет с помощью скрипта FastComments VanillaJS. Шаблон записывает `uuid` истории в атрибут `data-story-uuid` контейнера виджета, а скрипт передает его в виджет как `urlId`.

Добавьте следующее в шаблон, который рендерит историю, в позицию, где должны появиться комментарии. Замените `STORY_UUID` на шаблонное выражение, которое выводит `uuid` истории.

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

Если вы вошли в FastComments, приведенный выше фрагмент содержит ваш ID арендатора. В противном случае замените `demo` на ваш ID арендатора.

Для аккаунтов в регионе ЕС загружайте скрипт с `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и добавьте `region: 'eu'` в объект конфигурации.

В одностраничном приложении, которое загружает истории в браузере, передавайте `story.uuid` напрямую в `urlId` вместо чтения из атрибута. `@storyblok/api-client` поддерживает актуальные версии Chrome, Edge, Firefox и Safari.

У FastComments также есть библиотеки для других фронтенд-фреймворков. Каждая из них принимает опцию `urlId`, в которую передается UUID истории таким же образом:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)