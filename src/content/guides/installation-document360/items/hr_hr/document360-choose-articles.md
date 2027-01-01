Prilagođeni JavaScript primjenjuje se na cijeli projekt, uključujući sve radne prostore i jezike. Da biste prikazali komentare samo na nekim člancima, zamijenite funkciju `shouldShowComments` u kodu iz [Koraka 2](#document360-add-javascript). Funkcija prima putanju članka i vraća `true` za prikaz komentara ili `false` za njihovo skrivanje.

Slug članka posljednji je segment njegovog URL-a. Na primjer, slug od `docs.example.com/docs/set-up-billing` je `set-up-billing`.

#### Isključi članke

[inline-code-attrs-start title = 'Sakrij komentare na odabranim člancima'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Uključi samo odabrane članke

[inline-code-attrs-start title = 'Prikaži komentare samo na odabranim člancima'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Ograniči komentare na jedan radni prostor

U projektu s više od jednog radnog prostora URL članka može sadržavati slug radnog prostora, kao u `docs.example.com/v1/docs/set-up-billing`. Zamijenite `/v1/` segmentom putanje vašeg radnog prostora:

[inline-code-attrs-start title = 'Prikaži komentare u jednom radnom prostoru'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

`Code inclusion/exclusion conditions` u `Connections` > `Integrations` odnose se na integracije. Ne odnose se na kod u kartici `JavaScript`.