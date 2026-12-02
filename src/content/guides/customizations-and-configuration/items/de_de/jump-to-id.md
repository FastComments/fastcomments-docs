[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Setzen Sie *jumpToId* auf die ID eines Kommentars, um beim Laden des Widgets zu diesem Kommentar zu scrollen. Das Widget lädt die Seite, auf der sich der Kommentar befindet, und blendet die Antworten darüber ein, falls diese eingeklappt sind.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Zu einem Kommentar scrollen'; code-example-end]

Um zusätzlich das Antwortfeld dieses Kommentars zu öffnen und den Cursor darin zu platzieren, setzen Sie *openReply* auf true:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Antwortfeld eines Kommentars öffnen'; code-example-end]

*openReply* hat ohne *jumpToId* keine Wirkung. Das Antwortfeld öffnet sich nicht, wenn auf den Kommentar nicht geantwortet werden kann, z. B. wenn der Kommentar gesperrt ist, der Thread geschlossen ist oder das Widget schreibgeschützt ist.