Te kroki dotyczą aplikacji Softr Classic.

Blok Item Details wyświetla każdy rekord na tej samej stronie. Rekord jest wybierany przez URL, na przykład `https://yourapp.softr.app/item-details?recordId=XXXXX`. Jeden blok Custom Code na tej stronie obsługuje wszystkie rekordy, a kod używa identyfikatora rekordu do identyfikacji wątku komentarzy.

1. Otwórz stronę zawierającą blok Item Details w Softr Studio.
2. Dodaj blok poniżej bloku Item Details i wybierz `Static`, a następnie `Custom code`.
3. Otwórz ustawienia bloku i wklej następujący kod:

[inline-code-attrs-start title = 'Kod FastComments dla Item Details w Softr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Adresy SEO Softr kończą się na /r/ po którym następuje identyfikator rekordu.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // Bez rekordu nie ma wątku do wyświetlenia.
        if (!recordId) {
            return;
        }

        window.fcConfigs = [{
            tenantId: 'demo',
            urlId: 'softr-record-' + recordId,
            url: window.location.href,
            pageTitle: document.title
        }];
    })();
</script>
[inline-code-end]

Zamień `demo` na swój identyfikator tenant, który jest widoczny na [stronie kodu konta](https://fastcomments.com/auth/my-account/get-acct-code).

Opublikuj aplikację, a następnie otwórz dwa rekordy z listy. Każdy rekord ma własny wątek komentarzy.

#### Adresy URL rekordów

Softr dokumentuje dwie formy adresu URL dla rekordu: parametr zapytania `recordId` oraz formę SEO `https://yourdomain.com/page-name/SEO-slug/r/recordID`. Kod odczytuje identyfikator rekordu z obu form.

Jeśli adres URL nie zawiera identyfikatora rekordu, kod nie renderuje widżetu.

#### Używanie kilku stron Item Details

Wątek jest identyfikowany przez identyfikator rekordu, a nie przez stronę. Jeśli dwie strony Item Details wyświetlają ten sam rekord, obie pokazują te same komentarze. Aby rozdzielić wątki, zmień prefiks `softr-record-` na jednej ze stron. Szczegóły znajdziesz w [URL ID](/guide-customizations-and-configuration.html#url-id).