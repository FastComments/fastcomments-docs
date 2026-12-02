Kopirajte sledeći kod u `scripts/fastcomments.js`:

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

Ako ste prijavljeni na FastComments, gornji isečak sadrži vaš tenant ID. U suprotnom, zamenite `demo` svojim tenant ID-om.

Skripta se ponaša na sledeći način:

- `hexo.extend.injector.register` ubacuje HTML pre zatvarajuće `</body>` oznake svake generisane stranice.
- Treći argument, `post`, ograničava ubacivanje na stranice objava, tj. na stranice gde je Hexo-ova pomoćna funkcija `is_post()` `true`. Početna, arhiva, kategorije, tagovi i samostalne stranice ne dobijaju vidžet. Objava koja postavi drugačiji `layout` u svom front-matter-u se uparuje po tom nazivu layouta umesto `post`.
- Kontejner vidžeta se postavlja nakon prvog `<article>` elementa na stranici. Ako tema ne koristi `<article>` element, kontejner se dodaje na kraj tela stranice.
- `urlId` je postavljen na putanju objave, na primer `/2026/01/15/hello-world/`. Nit komentara za objavu se identifikuje ovom putanjom, tako da se ista nit učitava i na lokalnom preview serveru i na deployovanom sajtu. Ako kasnije promenite podešavanja `permalink` ili `root` u `_config.yml`, putanje se menjaju i postojeće niti više nisu uparene sa svojim objavama.

Ubacene vrednosti se generišu jednom kada se Hexo pokrene, pa kod čita putanju stranice u pregledaču preko `window.location.pathname` umesto da koristi template promenljive kao što je `page.path`.