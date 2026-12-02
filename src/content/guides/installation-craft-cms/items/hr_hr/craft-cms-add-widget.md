Otvorite predložak unosa i dodajte sljedeći kod na mjesto gdje se komentari trebaju pojaviti, obično nakon tijela unosa.

[inline-code-attrs-start title = 'Isječak predloška unosa za Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Zamijenite `demo` svojim ID-om stanara (tenant ID), koji je prikazan u [isječku koda u vašem FastComments računu](https://fastcomments.com/auth/my-account/get-acct-code).

Ako predložak nasljeđuje raspored pomoću `{% extends %}`, postavite kod unutar `{% block %}` koji ispisuje sadržaj stranice. Twig ne dopušta da predložak koji nasljeđuje drugi predložak ispisuje sadržaj izvan blokova.

Isječak koristi sljedeća svojstva unosa:

- `entry.id`: ID elementa unosa. Koristi se kao [urlId](/guide-customizations-and-configuration.html#url-id), tako da nit ostaje povezana s unosom kada se promijeni njegov slug ili `Entry URI Format` sekcije.
- `entry.url`: puni URL unosa. FastComments ga koristi za povezivanje na unos iz e-mailova s obavijestima i stranice za moderaciju.
- `entry.title`: naslov unosa, pohranjuje se s niti radi korištenja u alatima za moderaciju.

Filter `e('js')` izbjegava (escape) vrijednosti kako navodnici u naslovu ili URL-u ne bi prekinuli JavaScript niz.

Spremite predložak i učitajte unos iz sekcije. Widget za komentare pojavljuje se na mjestu gdje je kod dodan.