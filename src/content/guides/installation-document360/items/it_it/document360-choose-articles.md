Il JavaScript personalizzato si applica all'intero progetto, inclusi tutti gli workspace e le lingue. Per mostrare i commenti solo su alcuni articoli, sostituisci la funzione `shouldShowComments` nel codice dello [Step 2](#document360-add-javascript). La funzione riceve il percorso dell'articolo e restituisce `true` per mostrare i commenti o `false` per nasconderli.

Lo slug di un articolo è l'ultimo segmento del suo URL. Ad esempio, lo slug di `docs.example.com/docs/set-up-billing` è `set-up-billing`.

#### Escludere Articoli

[inline-code-attrs-start title = 'Nascondere i Commenti su Articoli Selezionati'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Includere Solo gli Articoli Selezionati

[inline-code-attrs-start title = 'Mostrare i Commenti Solo su Articoli Selezionati'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Limitare i Commenti a uno Workspace

In un progetto con più di uno workspace, l'URL dell'articolo può contenere lo slug dello workspace, come in `docs.example.com/v1/docs/set-up-billing`. Sostituisci `/v1/` con il segmento di percorso del tuo workspace:

[inline-code-attrs-start title = 'Mostrare i Commenti in un Solo Workspace'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

Le `Code inclusion/exclusion conditions` in `Connections` > `Integrations` si applicano alle integrazioni. Non si applicano al codice nella scheda `JavaScript`.