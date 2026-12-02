Frontendovi koji renderuju HTML iz šablona, ili koji ne koriste FastComments framework biblioteku, mogu da učitaju vidžet pomoću FastComments VanillaJS skripte. Šablon upisuje `sys.id` unosa u atribut `data-entry-id` na kontejneru vidžeta, a skripta ga prosleđuje vidžetu kao `urlId`.

Dodajte sledeće u šablon koji renderuje unos, na poziciju gde bi komentari trebalo da se pojave. Zamenite `ENTRY_ID` šablon izrazom koji ispisuje `sys.id` unosa.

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

Ako ste prijavljeni na FastComments, gornji isečak sadrži vaš tenant ID. U suprotnom, zamenite `demo` svojim tenant ID-om.

Za naloge u EU regionu, učitajte skriptu sa `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodajte `region: 'eu'` u konfiguracioni objekat.

U jednostraničnoj aplikaciji koja dohvata unose u pregledaču pomoću `contentful` biblioteke, prosledite `entry.sys.id` direktno na `urlId` umesto da ga čitate iz atributa.

FastComments takođe ima biblioteke za druge frontend frameworkove. Svaka od njih prihvata opciju `urlId` koja prima ID unosa na isti način:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)