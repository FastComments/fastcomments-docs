Niestandardowy JavaScript dotyczy całego projektu, w tym wszystkich obszarów roboczych i języków. Aby wyświetlać komentarze tylko na niektórych artykułach, zastąp funkcję `shouldShowComments` w kodzie z [Kroku 2](#document360-add-javascript). Funkcja otrzymuje ścieżkę artykułu i zwraca `true`, aby wyświetlić komentarze, lub `false`, aby je ukryć.

Slug artykułu to ostatni segment jego adresu URL. Na przykład slug adresu `docs.example.com/docs/set-up-billing` to `set-up-billing`.

#### Wykluczanie artykułów

[inline-code-attrs-start title = 'Ukrywanie komentarzy na wybranych artykułach'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Uwzględnianie tylko wybranych artykułów

[inline-code-attrs-start title = 'Wyświetlanie komentarzy tylko na wybranych artykułach'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Ograniczanie komentarzy do obszaru roboczego

W projekcie z więcej niż jednym obszarem roboczym adres URL artykułu może zawierać slug obszaru roboczego, jak w `docs.example.com/v1/docs/set-up-billing`. Zastąp `/v1/` segmentem ścieżki Twojego obszaru roboczego:

[inline-code-attrs-start title = 'Wyświetlanie komentarzy w jednym obszarze roboczym'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

`Code inclusion/exclusion conditions` w `Connections` > `Integrations` dotyczą integracji. Nie dotyczą one kodu w zakładce `JavaScript`.