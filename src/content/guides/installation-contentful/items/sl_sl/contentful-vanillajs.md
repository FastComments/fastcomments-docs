Frontendi, ki izrisujejo HTML iz predloge ali ne uporabljajo FastComments knjižnice za ogrodje, lahko naložijo pripomoček z FastComments VanillaJS skripto. Predloga zapiše `sys.id` vstopa v atribut `data-entry-id` na vsebniku pripomočka, skripta pa ga podala pripomočku kot `urlId`.

Dodajte naslednje v predlogo, ki izrisuje vstop, na mesto, kjer naj se prikažejo komentarji. Zamenjajte `ENTRY_ID` s predlogovnim izrazom, ki izpiše `sys.id` vstopa.

[inline-code-attrs-start title = 'Contentful FastComments koda'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Če ste prijavljeni v FastComments, zgornji izsek vsebuje vaš ID najemnika. V nasprotnem primeru zamenjajte `demo` z ID-jem vašega najemnika.

Za račune v regiji EU naložite skripto iz `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` in v konfiguracijski objekt dodajte `region: 'eu'`.

V enostranski aplikaciji, ki pridobiva vstope v brskalniku s knjižnico `contentful`, podajte `entry.sys.id` neposredno na `urlId` namesto branja iz atributa.

FastComments ima knjižnice tudi za druga frontend ogrodja. Vsaka od njih sprejme možnost `urlId`, ki na enak način sprejme ID vstopa:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)