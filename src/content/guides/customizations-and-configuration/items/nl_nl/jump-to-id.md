[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Stel *jumpToId* in op de id van een reactie om naar die reactie te scrollen wanneer de widget laadt. De widget laadt de pagina waarop de reactie staat en klapt de antwoorden erboven open als ze ingeklapt zijn.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Scrollen naar een reactie'; code-example-end]

Om ook het antwoordvak van die reactie te openen en de cursor daarin te plaatsen, stel je *openReply* in op true:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Het antwoordvak van een reactie openen'; code-example-end]

*openReply* heeft geen effect zonder *jumpToId*. Het antwoordvak wordt niet geopend als er niet op de reactie kan worden gereageerd, bijvoorbeeld wanneer de reactie is vergrendeld, de thread is gesloten of de widget alleen-lezen is.