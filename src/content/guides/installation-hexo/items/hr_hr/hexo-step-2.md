Kopirajte sljedeći kod u `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Hexo FastComments skripta'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo.extend.injector.register('body_end', `
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.createElement('div');
        container.id = 'fastcomments-widget';
        var article = document.querySelector('article');
        if (article) {
            article.insertAdjacentElement('afterend', container);
        } else {
            document.body.appendChild(container);
        }
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
`, 'post');
[inline-code-end]

Ako ste prijavljeni u FastComments, gornji isječak sadrži vaš tenant ID. Inače, zamijenite `demo` svojim tenant ID-om.

Skripta se ponaša na sljedeći način:

- `hexo.extend.injector.register` ubacuje HTML prije zatvarajuće `</body>` oznake svake generirane stranice.
- Treći argument, `post`, ograničava ubacivanje na stranice objava, tj. stranice gdje je Hexo-ov pomoćnik `is_post()` `true`. Početna, arhiva, kategorije, oznake i samostalne stranice ne primaju widget. Objava koja postavi drugi `layout` u svom front-matteru prepoznaje se po tom nazivu layouta umjesto po `post`.
- Kontejner widgeta smješta se nakon prvog `<article>` elementa na stranici. Ako tema ne koristi `<article>` element, kontejner se dodaje na kraj tijela stranice.
- `urlId` postavlja se na putanju objave, npr. `/2026/01/15/hello-world/`. Nit komentara za objavu identificira se ovom putanjom, pa se ista nit učitava i na lokalnom poslužitelju za pregled i na objavljenom sajtu. Ako kasnije promijenite postavke `permalink` ili `root` u `_config.yml`, putanje se mijenjaju i postojeće niti više nisu povezane sa svojim objavama.

Ubačene vrijednosti generiraju se jednom kada se Hexo pokrene, pa kod čita putanju stranice u pregledniku pomoću `window.location.pathname` umjesto korištenja varijabli predloška poput `page.path`.