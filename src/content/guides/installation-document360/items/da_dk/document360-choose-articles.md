Custom JavaScript gælder for hele projektet, herunder alle workspaces og sprog. For kun at vise kommentarer på nogle artikler skal du erstatte `shouldShowComments`-funktionen i koden fra [Trin 2](#document360-add-javascript). Funktionen modtager artiklens sti og returnerer `true` for at vise kommentarer eller `false` for at skjule dem.

En artikels slug er det sidste segment af dens URL. For eksempel er slugen af `docs.example.com/docs/set-up-billing` `set-up-billing`.

#### Ekskluder artikler

[inline-code-attrs-start title = 'Skjul kommentarer på udvalgte artikler'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Inkluder kun udvalgte artikler

[inline-code-attrs-start title = 'Vis kun kommentarer på udvalgte artikler'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Begræns kommentarer til ét workspace

I et projekt med mere end ét workspace kan artikel-URL'en indeholde workspacets slug, som i `docs.example.com/v1/docs/set-up-billing`. Erstat `/v1/` med stisegmentet for dit workspace:

[inline-code-attrs-start title = 'Vis kommentarer i ét workspace'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

`Code inclusion/exclusion conditions` i `Connections` > `Integrations` gælder for integrationer. De gælder ikke for kode i `JavaScript`-fanen.