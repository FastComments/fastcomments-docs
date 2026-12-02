[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Установите *jumpToId* в id комментария, чтобы при загрузке виджета выполнить прокрутку к этому комментарию. Виджет загружает страницу, на которой находится комментарий, и разворачивает ответы над ним, если они свёрнуты.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Прокрутка к комментарию'; code-example-end]

Чтобы также открыть поле ответа этого комментария и поместить в него курсор, установите *openReply* в true:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Открытие поля ответа комментария'; code-example-end]

*openReply* не действует без *jumpToId*. Поле ответа не откроется, если на комментарий нельзя ответить, например, когда комментарий заблокирован, ветка закрыта или виджет работает в режиме «только чтение».