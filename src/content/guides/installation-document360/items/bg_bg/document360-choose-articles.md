Персонализираният JavaScript се прилага за целия проект, включително всички работни пространства и езици. За да показвате коментари само на някои статии, заменете функцията `shouldShowComments` в кода от [Стъпка 2](#document360-add-javascript). Функцията получава пътя на статията и връща `true` за показване на коментари или `false` за скриването им.

Slug на статията е последният сегмент от нейния URL адрес. Например, slug на `docs.example.com/docs/set-up-billing` е `set-up-billing`.

#### Изключване на статии

[inline-code-attrs-start title = 'Скриване на коментари на избрани статии'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Включване само на избрани статии

[inline-code-attrs-start title = 'Показване на коментари само на избрани статии'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Ограничаване на коментарите до едно работно пространство

В проект с повече от едно работно пространство URL адресът на статията може да съдържа slug на работното пространство, както в `docs.example.com/v1/docs/set-up-billing`. Заменете `/v1/` със сегмента от пътя на вашето работно пространство:

[inline-code-attrs-start title = 'Показване на коментари в едно работно пространство'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

Настройката `Code inclusion/exclusion conditions` в `Connections` > `Integrations` се отнася за интеграциите. Тя не се отнася за кода в раздела `JavaScript`.