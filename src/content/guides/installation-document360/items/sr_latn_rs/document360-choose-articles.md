Prilagođeni JavaScript primenjuje se na ceo projekat, uključujući sve radne prostore i jezike. Da biste prikazali komentare samo na nekim člancima, zamenite funkciju `shouldShowComments` u kodu iz [Koraka 2](#document360-add-javascript). Funkcija prima putanju članka i vraća `true` za prikaz komentara ili `false` za njihovo sakrivanje.

Slug članka je poslednji segment njegovog URL-a. Na primer, slug adrese `docs.example.com/docs/set-up-billing` je `set-up-billing`.

#### Isključi članke

[inline-code-attrs-start title = 'Sakrij komentare na izabranim člancima'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Uključi samo izabrane članke

[inline-code-attrs-start title = 'Prikaži komentare samo na izabranim člancima'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Ograniči komentare na jedan radni prostor

U projektu sa više od jednog radnog prostora, URL članka može sadržati slug radnog prostora, kao u `docs.example.com/v1/docs/set-up-billing`. Zamenite `/v1/` segmentom putanje vašeg radnog prostora:

[inline-code-attrs-start title = 'Prikaži komentare u jednom radnom prostoru'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

Uslovi `Code inclusion/exclusion conditions` u odeljku `Connections` > `Integrations` odnose se na integracije. Oni se ne odnose na kod u tabu `JavaScript`.