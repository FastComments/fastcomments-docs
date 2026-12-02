Фронтендови који приказују HTML из шаблона, или који не користе FastComments библиотеку за фрејмворк, могу учитати виџет помоћу FastComments VanillaJS скрипте. Шаблон уписује `uuid` приче у атрибут `data-story-uuid` на контејнеру виџета, а скрипта га прослеђује виџету као `urlId`.

Додајте следеће у шаблон који приказује причу, на позицију где треба да се појаве коментари. Замените `STORY_UUID` шаблонским изразом који исписује `uuid` приче.

[inline-code-attrs-start title = 'Storyblok FastComments код'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Ако сте пријављени на FastComments, горњи исечак садржи ваш ID станара (tenant ID). У супротном, замените `demo` вашим ID-јем станара.

За налоге у EU региону, учитајте скрипту са `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и додајте `region: 'eu'` у конфигурациони објекат.

У једностраничној апликацији која преузима приче у прегледачу, проследите `story.uuid` директно у `urlId` уместо да га читате из атрибута. `@storyblok/api-client` подржава тренутне верзије Chrome, Edge, Firefox и Safari прегледача.

FastComments такође има библиотеке за друге фронтенд фрејмворке. Свака од њих прихвата опцију `urlId` која на исти начин прихвата UUID приче:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)