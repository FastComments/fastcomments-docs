Custom JavaScript is van toepassing op het hele project, inclusief alle workspaces en talen. Om reacties alleen op sommige artikelen te tonen, vervang je de `shouldShowComments` functie in de code van [Stap 2](#document360-add-javascript). De functie ontvangt het pad van het artikel en geeft `true` terug om reacties te tonen of `false` om ze te verbergen.

De slug van een artikel is het laatste segment van de URL. De slug van `docs.example.com/docs/set-up-billing` is bijvoorbeeld `set-up-billing`.

#### Artikelen uitsluiten

[inline-code-attrs-start title = 'Reacties verbergen op geselecteerde artikelen'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Alleen geselecteerde artikelen opnemen

[inline-code-attrs-start title = 'Reacties alleen tonen op geselecteerde artikelen'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Reacties beperken tot een workspace

In een project met meer dan één workspace kan de URL van het artikel de slug van de workspace bevatten, zoals in `docs.example.com/v1/docs/set-up-billing`. Vervang `/v1/` door het padsegment van jouw workspace:

[inline-code-attrs-start title = 'Reacties tonen in één workspace'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

De `Code inclusion/exclusion conditions` in `Connections` > `Integrations` zijn van toepassing op integraties. Ze zijn niet van toepassing op code in het `JavaScript` tabblad.