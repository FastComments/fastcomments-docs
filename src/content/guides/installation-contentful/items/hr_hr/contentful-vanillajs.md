Frontendovi koji renderiraju HTML iz predloška, ili koji ne koriste FastComments framework biblioteku, mogu učitati widget pomoću FastComments VanillaJS skripte. Predložak upisuje `sys.id` unosa u atribut `data-entry-id` na spremniku widgeta, a skripta ga prosljeđuje widgetu kao `urlId`.

Dodajte sljedeće u predložak koji renderira unos, na poziciju gdje bi se komentari trebali pojaviti. Zamijenite `ENTRY_ID` izrazom predloška koji ispisuje `sys.id` unosa.

[inline-code-attrs-start title = 'Contentful FastComments kod'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Ako ste prijavljeni u FastComments, gornji isječak sadrži vaš tenant ID. U suprotnom, zamijenite `demo` svojim tenant ID-om.

Za račune u EU regiji, učitajte skriptu s `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodajte `region: 'eu'` u konfiguracijski objekt.

U jednostraničnoj aplikaciji koja dohvaća unose u pregledniku pomoću `contentful` biblioteke, proslijedite `entry.sys.id` izravno u `urlId` umjesto da ga čitate iz atributa.

FastComments također ima biblioteke za druge frontend frameworkove. Svaka od njih prihvaća opciju `urlId` koja prima ID unosa na isti način:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)