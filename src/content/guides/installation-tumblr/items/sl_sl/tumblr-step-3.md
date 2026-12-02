V temi HTML poiščite zapiralno oznako `{/block:Posts}`. Tumblr vsebino med `{block:Posts}` in `{/block:Posts}` izriše enkrat za vsako objavo. Naslednjo kodo prilepite neposredno pred `{/block:Posts}`:

[inline-code-attrs-start title = 'Koda FastComments za Tumblr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

Ko ste prijavljeni v FastComments, izrezek vsebuje vaš ID najemnika namesto `demo`. Če še vedno prikazuje `tenantId: 'demo'`, se prijavite in ponovno naložite to stran, ali pa zamenjajte `demo` z vašim ID najemnika.

Za preverjanje rezultata kliknite `Update Preview`. Ko končate, kliknite puščico za nazaj in nato `Save`.

Koda deluje takole:

- `{block:PermalinkPage}` izriše svojo vsebino samo na straneh objav s stalno povezavo, zato pripomoček ni dodan na straneh, ki prikazujejo več objav.
- `{PostID}` je številčni ID objave in se uporablja kot `urlId`. Niti komentarjev ostane povezana z objavo, tudi če se njena stalna povezava spremeni.
- `{JSPermalink}` izpiše stalno povezavo objave kot niz v JavaScriptu, skupaj z navednicami. Shranjena je kot povezava do objave v obvestilih in orodjih za moderiranje.

Če želite pripomoček postaviti drugam na stran s stalno povezavo, premaknite kodo na drugo mesto znotraj bloka `{block:Posts}`.