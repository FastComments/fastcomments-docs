Otwórz szablon wpisu i dodaj następujący kod w miejscu, gdzie mają pojawiać się komentarze, zwykle po treści wpisu.

[inline-code-attrs-start title = 'Fragment szablonu wpisu Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Zastąp `demo` swoim identyfikatorem tenant, który jest widoczny w [fragmencie kodu na koncie FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Jeśli szablon rozszerza układ za pomocą `{% extends %}`, umieść kod wewnątrz bloku `{% block %}`, który wyświetla zawartość strony. Twig nie pozwala szablonowi rozszerzającemu inny szablon na wyświetlanie zawartości poza blokami.

Fragment kodu wykorzystuje następujące właściwości wpisu:

- `entry.id`: identyfikator elementu wpisu. Jest używany jako [urlId](/guide-customizations-and-configuration.html#url-id), dzięki czemu wątek pozostaje powiązany z wpisem, gdy zmienia się jego slug lub `Entry URI Format` sekcji.
- `entry.url`: pełny adres URL wpisu. FastComments używa go do linkowania do wpisu w e-mailach powiadomień i na stronie moderacji.
- `entry.title`: tytuł wpisu, przechowywany wraz z wątkiem do wykorzystania w narzędziach moderacji.

Filtr `e('js')` escapuje wartości, aby cudzysłowy w tytule lub adresie URL nie uszkodziły ciągu znaków JavaScript.

Zapisz szablon i załaduj wpis z sekcji. Widżet komentarzy pojawi się w miejscu, gdzie dodano kod.