Користувацький JavaScript застосовується до всього проєкту, включно з усіма робочими просторами та мовами. Щоб показувати коментарі лише в деяких статтях, замініть функцію `shouldShowComments` у коді з [Кроку 2](#document360-add-javascript). Функція отримує шлях статті та повертає `true`, щоб показати коментарі, або `false`, щоб їх приховати.

Slug статті — це останній сегмент її URL. Наприклад, slug для `docs.example.com/docs/set-up-billing` — це `set-up-billing`.

#### Виключення статей

[inline-code-attrs-start title = 'Приховати коментарі у вибраних статтях'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Включення лише вибраних статей

[inline-code-attrs-start title = 'Показувати коментарі лише у вибраних статтях'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Обмеження коментарів робочим простором

У проєкті з більш ніж одним робочим простором URL статті може містити slug робочого простору, як у `docs.example.com/v1/docs/set-up-billing`. Замініть `/v1/` на сегмент шляху вашого робочого простору:

[inline-code-attrs-start title = 'Показувати коментарі в одному робочому просторі'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

`Code inclusion/exclusion conditions` у розділі `Connections` > `Integrations` стосуються інтеграцій. Вони не застосовуються до коду у вкладці `JavaScript`.