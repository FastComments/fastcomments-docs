[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Поставите *jumpToId* на id коментара да би се при учитавању виџета померило на тај коментар. Виџет учитава страницу на којој се коментар налази и, ако су скупљени, проширује одговоре изнад њега.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Померање на коментар'; code-example-end]

Да бисте такође отворили поље за одговор тог коментара и поставили курсор у њега, поставите *openReply* на true:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Отварање поља за одговор коментара'; code-example-end]

*openReply* нема ефекта без *jumpToId*. Поље за одговор се не отвара ако на коментар није могуће одговорити, на пример када је коментар закључан, нит је затворена или је виџет у режиму само за читање.