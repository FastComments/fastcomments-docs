[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Ustaw *jumpToId* na identyfikator komentarza, aby przewinąć do tego komentarza po załadowaniu widżetu. Widżet ładuje stronę, na której znajduje się komentarz, i rozwija odpowiedzi nad nim, jeśli są zwinięte.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Przewijanie do komentarza'; code-example-end]

Aby dodatkowo otworzyć pole odpowiedzi tego komentarza i umieścić w nim kursor, ustaw *openReply* na true:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Otwieranie pola odpowiedzi komentarza'; code-example-end]

*openReply* nie ma efektu bez *jumpToId*. Pole odpowiedzi nie otworzy się, jeśli nie można odpowiedzieć na komentarz, na przykład gdy komentarz jest zablokowany, wątek jest zamknięty lub widżet jest tylko do odczytu.