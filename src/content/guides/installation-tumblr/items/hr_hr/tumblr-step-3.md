U HTML-u teme pronađite završnu oznaku `{/block:Posts}`. Tumblr sve između `{block:Posts}` i `{/block:Posts}` prikazuje jednom za svaku objavu. Zalijepite sljedeći kod neposredno prije `{/block:Posts}`:

[inline-code-attrs-start title = 'FastComments kod za Tumblr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Kada ste prijavljeni u FastComments, isječak sadrži vaš ID stanara umjesto `demo`. Ako i dalje prikazuje `tenantId: 'demo'`, prijavite se i ponovno učitajte ovu stranicu ili zamijenite `demo` svojim ID-om stanara.

Da biste provjerili rezultat, kliknite `Update Preview`. Kada završite, kliknite strelicu za povratak, a zatim `Save`.

Kod radi na sljedeći način:

- `{block:PermalinkPage}` prikazuje svoj sadržaj samo na stranicama stalnih veza objava, pa se widget ne dodaje na stranice koje prikazuju više objava.
- `{PostID}` je numerički ID objave i koristi se kao `urlId`. Nit komentara ostaje povezana s objavom ako se njezina stalna veza promijeni.
- `{JSPermalink}` ispisuje stalnu vezu objave kao JavaScript niz, uključujući navodnike. Pohranjuje se kao poveznica na objavu u obavijestima i alatima za moderaciju.

Da biste postavili widget na drugo mjesto na stranici stalne veze, premjestite kod na drugu lokaciju unutar bloka `{block:Posts}`.