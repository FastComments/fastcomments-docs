Frontendovi koji renderuju HTML iz šablona, ili koji ne koriste FastComments framework biblioteku, mogu učitati vidžet pomoću FastComments VanillaJS skripte. Šablon upisuje `uuid` priče u atribut `data-story-uuid` na kontejneru vidžeta, a skripta ga prosleđuje vidžetu kao `urlId`.

Dodajte sledeće u šablon koji renderuje priču, na poziciju gde bi komentari trebalo da se pojave. Zamenite `STORY_UUID` izrazom šablona koji ispisuje `uuid` priče.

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

Ako ste prijavljeni na FastComments, gornji isečak sadrži vaš tenant ID. U suprotnom, zamenite `demo` svojim tenant ID-om.

Za naloge u EU regionu, učitajte skriptu sa `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodajte `region: 'eu'` u konfiguracioni objekat.

U jednostraničnoj aplikaciji koja preuzima priče u pretraživaču, prosledite `story.uuid` direktno na `urlId` umesto da ga čitate iz atributa. `@storyblok/api-client` podržava aktuelne verzije Chrome, Edge, Firefox i Safari pretraživača.

FastComments takođe ima biblioteke za druge frontend frameworkove. Svaka od njih prihvata opciju `urlId` koja prima UUID priče na isti način:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)