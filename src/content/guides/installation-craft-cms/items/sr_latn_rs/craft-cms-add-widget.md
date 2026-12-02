Otvorite šablon unosa i dodajte sledeći kod na mestu gde bi komentari trebalo da se pojave, obično posle tela unosa.

[inline-code-attrs-start title = 'Craft CMS Entry Template Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Zamenite `demo` svojim tenant ID-om, koji je prikazan u [code snippet u vašem FastComments nalogu](https://fastcomments.com/auth/my-account/get-acct-code).

Ako šablon nasleđuje layout pomoću `{% extends %}`, postavite kod unutar `{% block %}` koji prikazuje sadržaj stranice. Twig ne dozvoljava da šablon koji nasleđuje drugi šablon prikazuje sadržaj van blokova.

Snippet koristi sledeće osobine unosa:

- `entry.id`: element ID unosa. Koristi se kao [urlId](/guide-customizations-and-configuration.html#url-id), tako da nit ostaje vezana za unos kada se promeni njegov slug ili `Entry URI Format` sekcije.
- `entry.url`: pun URL unosa. FastComments ga koristi za povezivanje na unos iz emailova sa obaveštenjima i stranice za moderaciju.
- `entry.title`: naslov unosa, čuva se sa niti radi korišćenja u alatima za moderaciju.

Filter `e('js')` escapuje vrednosti tako da navodnici u naslovu ili URL-u ne prekidaju JavaScript string.

Sačuvajte šablon i učitajte unos iz sekcije. Vidžet za komentare pojavljuje se na mestu gde je kod dodat.