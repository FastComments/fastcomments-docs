[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Nastavite *jumpToId* na id komentarja, da se ob nalaganju pripomočka pomaknete do tega komentarja. Pripomoček naloži stran, na kateri je komentar, in razpre odgovore nad njim, če so zloženi.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Pomikanje do komentarja'; code-example-end]

Če želite odpreti tudi polje za odgovor tega komentarja in postaviti kazalko vanj, nastavite *openReply* na true:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Odpiranje polja za odgovor komentarja'; code-example-end]

*openReply* brez *jumpToId* nima učinka. Polje za odgovor se ne odpre, če na komentar ni mogoče odgovoriti, na primer ko je komentar zaklenjen, nit zaprta ali pa je pripomoček v načinu samo za branje.