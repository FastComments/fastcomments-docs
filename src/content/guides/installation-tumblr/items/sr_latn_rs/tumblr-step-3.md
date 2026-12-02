U HTML-u teme pronađite završnu oznaku `{/block:Posts}`. Tumblr renderuje sve između `{block:Posts}` i `{/block:Posts}` jednom za svaki post. Nalepite sledeći kod direktno pre `{/block:Posts}`:

[inline-code-attrs-start title = 'Tumblr FastComments kod'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Kada ste prijavljeni na FastComments, isečak sadrži vaš tenant ID umesto `demo`. Ako i dalje prikazuje `tenantId: 'demo'`, prijavite se i ponovo učitajte ovu stranicu, ili zamenite `demo` svojim tenant ID-om.

Da biste proverili rezultat, kliknite na `Update Preview`. Kada završite, kliknite na strelicu za nazad, a zatim na `Save`.

Kod funkcioniše na sledeći način:

- `{block:PermalinkPage}` renderuje svoj sadržaj samo na stranicama sa permalinkom posta, tako da vidžet nije dodat na stranice koje prikazuju više postova.
- `{PostID}` je numerički ID posta i koristi se kao `urlId`. Nit komentara ostaje vezana za post ako se njegov permalink promeni.
- `{JSPermalink}` ispisuje permalink posta kao JavaScript string, uključujući navodnike. Čuva se kao link ka postu u notifikacijama i alatkama za moderaciju.

Da biste pozicionirali vidžet na drugo mesto na stranici sa permalinkom, premestite kod na drugu lokaciju unutar bloka `{block:Posts}`.