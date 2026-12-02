Odprite predlogo vnosa in dodajte naslednjo kodo na mesto, kjer naj se prikažejo komentarji, običajno po telesu vnosa.

[inline-code-attrs-start title = 'Odlomek predloge vnosa Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ entry.id }}',
        url: '{{ entry.url|e('js') }}',
        pageTitle: '{{ entry.title|e('js') }}'
    });
</script>
[inline-code-end]

Zamenjajte `demo` s svojim ID-jem najemnika, ki je prikazan v [odlomku kode v vašem FastComments računu](https://fastcomments.com/auth/my-account/get-acct-code).

Če predloga razširja postavitev z `{% extends %}`, postavite kodo znotraj `{% block %}`, ki izpisuje vsebino strani. Twig ne dovoljuje, da predloga, ki razširja drugo predlogo, izpisuje vsebino izven blokov.

Odlomek uporablja naslednje lastnosti vnosa:

- `entry.id`: ID elementa vnosa. Uporablja se kot [urlId](/guide-customizations-and-configuration.html#url-id), tako da nit ostane povezana z vnosom, ko se spremeni njegov slug ali `Entry URI Format` sekcije.
- `entry.url`: polni URL vnosa. FastComments ga uporablja za povezavo do vnosa iz obvestilnih e-poštnih sporočil in strani za moderiranje.
- `entry.title`: naslov vnosa, ki se shrani skupaj z nitjo za uporabo v orodjih za moderiranje.

Filter `e('js')` ubeži vrednosti, da narekovaji v naslovu ali URL-ju ne pokvarijo niza JavaScript.

Shranite predlogo in naložite vnos iz sekcije. Widget za komentarje se prikaže na mestu, kjer je bila dodana koda.