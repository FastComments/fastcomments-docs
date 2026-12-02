Фронтендови који приказују HTML из шаблона, или који не користе FastComments библиотеку за фрејмворк, могу учитати виџет помоћу FastComments VanillaJS скрипте. Шаблон уписује `sys.id` уноса у атрибут `data-entry-id` на контејнеру виџета, а скрипта га прослеђује виџету као `urlId`.

Додајте следеће у шаблон који приказује унос, на позицију где треба да се појаве коментари. Замените `ENTRY_ID` шаблонским изразом који исписује `sys.id` уноса.

[inline-code-attrs-start title = 'Contentful FastComments код'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Ако сте пријављени на FastComments, горњи исечак садржи ваш ID станара (tenant ID). У супротном, замените `demo` својим ID-ом станара.

За налоге у EU региону, учитајте скрипту са `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и додајте `region: 'eu'` у конфигурациони објекат.

У једностраничној апликацији (SPA) која дохвата уносе у прегледачу помоћу `contentful` библиотеке, проследите `entry.sys.id` директно на `urlId` уместо да га читате из атрибута.

FastComments такође има библиотеке за друге фронтенд фрејмворке. Свака од њих прихвата опцију `urlId` која прима ID уноса на исти начин:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)