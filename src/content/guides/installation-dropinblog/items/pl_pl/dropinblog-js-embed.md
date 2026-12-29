Smart Snippet działa na stronach, które dodają DropInBlog za pomocą osadzenia JS, czyli `Blog Script` i `Blog Container` z sekcji `Code & Layout` w DropInBlog. Jest to zalecana metoda, ponieważ DropInBlog umieszcza sekcję komentarzy bezpośrednio po treści wpisu.

Strona korzystająca z osadzenia JS może zamiast tego dodać kod FastComments na własnej stronie, obok kodu DropInBlog. Użyj tej metody, gdy sekcja komentarzy ma być umieszczona poza kontenerem bloga, na przykład w części układu strony, której DropInBlog nie renderuje. Nie używaj obu metod jednocześnie, ponieważ sekcja komentarzy zostanie dodana dwukrotnie.

DropInBlog wyświetla listę wpisów i każdy wpis na tej samej stronie, a otwarcie wpisu odbywa się przez dodanie `?p=` oraz slugu wpisu do adresu. Poniższy kod ładuje sekcję komentarzy tylko wtedy, gdy adres zawiera `?p=`, więc lista wpisów i strony kategorii nie będą jej wyświetlać. Jeśli blog korzysta z DropInBlog SEO Supercharger dla czystych adresów URL wpisów, adresy nie zawierają `?p=`, więc zamiast tego użyj Smart Snippet.

Wklej kod do HTML strony bloga, bezpośrednio po `Blog Container`:

[inline-code-attrs-start title = 'Osadzenie DropInBlog JS z FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

Pierwsza linia to `Blog Container`, który już znajduje się na stronie. Zachowaj `Blog Script` z DropInBlog tam, gdzie się znajduje.

Przy tej metodzie sekcja komentarzy pojawia się poniżej wszystkiego, co DropInBlog renderuje dla wpisu, w tym linku `Back to Blog` i powiązanych wpisów. Aby wyświetlić ją bezpośrednio po treści wpisu, użyj Smart Snippet.