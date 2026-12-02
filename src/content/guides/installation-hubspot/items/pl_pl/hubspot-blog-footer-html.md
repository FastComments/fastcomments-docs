Zakładka `Templates` w ustawieniach bloga zawiera sekcje `Header HTML` i `Footer HTML`. HubSpot wyświetla Footer HTML za pomocą zmiennej HubL `standard_footer_includes`, którą szablony stron i blogów muszą umieścić przed zamykającym tagiem `</body>`. Kod dodany w tym miejscu działa na każdym wpisie bez edycji szablonu wpisu na blogu.

1. W swoim koncie HubSpot kliknij ikonę ustawień w górnym pasku nawigacji.
2. W lewym pasku bocznym przejdź do `Content` > `Blog`.
3. Jeśli konto ma więcej niż jeden blog, wybierz blog z menu rozwijanego `Current view`.
4. Kliknij zakładkę `Templates`.
5. Wybierz opcję `Use custom header/footer HTML for blog posts`. Bez tej opcji Footer HTML będzie stosowany również do strony listy wpisów bloga, która wtedy wyświetli własny wątek komentarzy.
6. Wklej poniższy fragment kodu do footer HTML dla wpisów na blogu.
7. Kliknij `Save` w lewym dolnym rogu.

[inline-code-attrs-start title = 'Fragment kodu Footer HTML dla bloga HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // Widget jest wstawiany po pierwszym elemencie pasującym do tego selektora.
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

Zamień `demo` na swój identyfikator tenant, który jest widoczny w [fragmencie kodu w Twoim koncie FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Skrypt umieszcza widget po pierwszym elemencie `<article>` na stronie. Jeśli Twój szablon wpisu na blogu nie otacza wpisu elementem `<article>`, ustaw `afterSelector` na selektor CSS pasujący do elementu, po którym mają się znaleźć komentarze, na przykład kontener treści wpisu. Jeśli żaden element nie pasuje, widget zostanie dodany na końcu elementu `<main>` lub na końcu strony, gdy nie ma elementu `<main>`.

Jeśli element o identyfikatorze `fastcomments-widget` już istnieje na stronie, skrypt wyrenderuje widget w tym elemencie.

`urlId` jest ustawiony na ścieżkę strony, dzięki czemu każdy wpis ma własny wątek komentarzy, a parametry zapytania lub inna domena nie tworzą osobnego wątku. Zmiana slugu URL wpisu zmienia jego ścieżkę, co rozpoczyna nowy, pusty wątek dla tego wpisu. Metoda z [osadzonym szablonem wpisu na blogu](#hubspot-blog-post-template) identyfikuje wątki natomiast po identyfikatorze wpisu.