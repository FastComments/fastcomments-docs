Пользовательский JavaScript применяется ко всему проекту, включая все рабочие пространства и языки. Чтобы показывать комментарии только на некоторых статьях, замените функцию `shouldShowComments` в коде из [Шага 2](#document360-add-javascript). Функция получает путь статьи и возвращает `true`, чтобы показать комментарии, или `false`, чтобы скрыть их.

Слаг (slug) статьи — это последний сегмент её URL. Например, слагом `docs.example.com/docs/set-up-billing` является `set-up-billing`.

#### Исключить статьи

[inline-code-attrs-start title = 'Скрыть комментарии на выбранных статьях'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Включить только выбранные статьи

[inline-code-attrs-start title = 'Показывать комментарии только на выбранных статьях'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Ограничить комментарии одним рабочим пространством

В проекте с более чем одним рабочим пространством URL статьи может содержать слаг рабочего пространства, как в `docs.example.com/v1/docs/set-up-billing`. Замените `/v1/` на сегмент пути вашего рабочего пространства:

[inline-code-attrs-start title = 'Показывать комментарии в одном рабочем пространстве'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

Условия включения/исключения кода (`Code inclusion/exclusion conditions`) в разделе `Connections` > `Integrations` относятся к интеграциям. Они не применяются к коду на вкладке `JavaScript`.