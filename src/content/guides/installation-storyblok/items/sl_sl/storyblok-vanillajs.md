Frontendi, ki izrisujejo HTML iz predloge ali ne uporabljajo FastComments knjižnice za ogrodja, lahko widget naložijo z FastComments VanillaJS skripto. Predloga zapiše `uuid` zgodbe v atribut `data-story-uuid` na vsebniku widgeta, skripta pa ga podaja widgetu kot `urlId`.

Dodajte naslednje v predlogo, ki izrisuje zgodbo, na mesto, kjer naj se prikažejo komentarji. Zamenjajte `STORY_UUID` z izrazom predloge, ki izpiše `uuid` zgodbe.

[inline-code-attrs-start title = 'Storyblok FastComments koda'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Če ste prijavljeni v FastComments, zgornji izsek vsebuje vaš ID najemnika. V nasprotnem primeru zamenjajte `demo` z vašim ID-jem najemnika.

Za račune v regiji EU naložite skripto iz `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` in dodajte `region: 'eu'` v konfiguracijski objekt.

V enostranski aplikaciji, ki pridobiva zgodbe v brskalniku, podajte `story.uuid` neposredno v `urlId` namesto da bi ga brali iz atributa. `@storyblok/api-client` podpira trenutne različice brskalnikov Chrome, Edge, Firefox in Safari.

FastComments ima tudi knjižnice za druga frontend ogrodja. Vsaka od njih sprejme možnost `urlId`, ki na enak način sprejme UUID zgodbe:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)