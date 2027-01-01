Custom JavaScript velja za celoten projekt, vključno z vsemi delovnimi prostori in jeziki. Če želite prikazati komentarje samo na nekaterih člankih, zamenjajte funkcijo `shouldShowComments` v kodi iz [2. koraka](#document360-add-javascript). Funkcija prejme pot članka in vrne `true` za prikaz komentarjev ali `false` za njihovo skritje.

Slug članka je zadnji segment njegovega URL-ja. Na primer, slug naslova `docs.example.com/docs/set-up-billing` je `set-up-billing`.

#### Izključitev člankov

[inline-code-attrs-start title = 'Skrij komentarje na izbranih člankih'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Vključitev samo izbranih člankov

[inline-code-attrs-start title = 'Prikaži komentarje samo na izbranih člankih'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Omejitev komentarjev na delovni prostor

V projektu z več kot enim delovnim prostorom lahko URL članka vsebuje slug delovnega prostora, npr. `docs.example.com/v1/docs/set-up-billing`. Zamenjajte `/v1/` s segmentom poti vašega delovnega prostora:

[inline-code-attrs-start title = 'Prikaži komentarje v enem delovnem prostoru'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

Možnost `Code inclusion/exclusion conditions` v `Connections` > `Integrations` velja za integracije. Ne velja za kodo v zavihku `JavaScript`.