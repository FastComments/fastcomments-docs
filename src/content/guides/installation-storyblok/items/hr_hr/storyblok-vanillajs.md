Frontendovi koji renderiraju HTML iz predloška, ili koji ne koriste FastComments framework biblioteku, mogu učitati widget pomoću FastComments VanillaJS skripte. Predložak upisuje `uuid` priče u atribut `data-story-uuid` na spremniku widgeta, a skripta ga prosljeđuje widgetu kao `urlId`.

Dodajte sljedeće u predložak koji renderira priču, na poziciju gdje bi se komentari trebali pojaviti. Zamijenite `STORY_UUID` izrazom predloška koji ispisuje `uuid` priče.

[inline-code-attrs-start title = 'Storyblok FastComments kod'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Ako ste prijavljeni u FastComments, gornji isječak sadrži vaš tenant ID. Inače, zamijenite `demo` svojim tenant ID-om.

Za račune u EU regiji, učitajte skriptu s `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodajte `region: 'eu'` u konfiguracijski objekt.

U jednostraničnoj aplikaciji koja dohvaća priče u pregledniku, proslijedite `story.uuid` izravno u `urlId` umjesto da ga čitate iz atributa. `@storyblok/api-client` podržava trenutne verzije Chromea, Edgea, Firefoxa i Safarija.

FastComments također ima biblioteke za druge frontend frameworkove. Svaka od njih prihvaća opciju `urlId` koja na isti način prima UUID priče:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)