Прилагођени JavaScript примењује се на цео пројекат, укључујући све радне просторе и језике. Да бисте приказали коментаре само на неким чланцима, замените функцију `shouldShowComments` у коду из [Корака 2](#document360-add-javascript). Функција прима путању чланка и враћа `true` за приказивање коментара или `false` за њихово скривање.

Слаг чланка је последњи сегмент његовог URL-а. На пример, слаг адресе `docs.example.com/docs/set-up-billing` је `set-up-billing`.

#### Искључи чланке

[inline-code-attrs-start title = 'Сакриј коментаре на изабраним чланцима'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Укључи само изабране чланке

[inline-code-attrs-start title = 'Прикажи коментаре само на изабраним чланцима'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Ограничи коментаре на радни простор

У пројекту са више од једног радног простора, URL чланка може садржати слаг радног простора, као у `docs.example.com/v1/docs/set-up-billing`. Замените `/v1/` сегментом путање вашег радног простора:

[inline-code-attrs-start title = 'Прикажи коментаре у једном радном простору'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

Услови укључивања/искључивања кода (`Code inclusion/exclusion conditions`) у `Connections` > `Integrations` односе се на интеграције. Они се не односе на код у картици `JavaScript`.