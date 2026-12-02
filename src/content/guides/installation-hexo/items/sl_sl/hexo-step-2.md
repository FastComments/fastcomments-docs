Kopirajte naslednjo kodo v `scripts/fastcomments.js`:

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

Če ste prijavljeni v FastComments, zgornji izrezek vsebuje vaš ID najemnika. V nasprotnem primeru zamenjajte `demo` z vašim ID-jem najemnika.

Skripta deluje takole:

- `hexo.extend.injector.register` vstavi HTML pred zaključno oznako `</body>` vsake ustvarjene strani.
- Tretji argument, `post`, omeji vstavljanje na strani objav, torej strani, kjer je Hexojeva pomožna funkcija `is_post()` enaka `true`. Domača stran, arhiv, kategorije, oznake in samostojne strani ne dobijo pripomočka. Objava, ki v front-matter nastavi drugačen `layout`, se ujema po tem imenu postavitve namesto po `post`.
- Vsebnik pripomočka je postavljen za prvim elementom `<article>` na strani. Če tema ne uporablja elementa `<article>`, se vsebnik doda na konec telesa strani.
- `urlId` je nastavljen na pot objave, na primer `/2026/01/15/hello-world/`. Nit komentarjev za objavo je identificirana s to potjo, zato se ista nit naloži na lokalnem predoglednem strežniku in na objavljenem spletnem mestu. Če pozneje spremenite nastavitvi `permalink` ali `root` v `_config.yml`, se poti spremenijo in obstoječe niti se ne ujemajo več s svojimi objavami.

Vstavljeni vrednosti se ustvarita enkrat ob zagonu Hexa, zato koda prebere pot strani v brskalniku z `window.location.pathname` namesto uporabe spremenljivk predlog, kot je `page.path`.