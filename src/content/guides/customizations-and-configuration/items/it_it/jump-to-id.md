[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Imposta *jumpToId* sull'id di un commento per scorrere fino a quel commento quando il widget si carica. Il widget carica la pagina su cui si trova il commento ed espande le risposte sopra di esso se sono compresse.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Scorrimento fino a un commento'; code-example-end]

Per aprire anche la casella di risposta di quel commento e posizionarvi il cursore, imposta *openReply* su true:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Apertura della casella di risposta di un commento'; code-example-end]

*openReply* non ha effetto senza *jumpToId*. La casella di risposta non si apre se non è possibile rispondere al commento, ad esempio quando il commento è bloccato, la discussione è chiusa o il widget è in sola lettura.