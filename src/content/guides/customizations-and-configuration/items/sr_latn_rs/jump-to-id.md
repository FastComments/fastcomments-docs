[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Postavite *jumpToId* na id komentara da bi se pri učitavanju vidžeta skrolovalo do tog komentara. Vidžet učitava stranicu na kojoj se komentar nalazi i proširuje odgovore iznad njega ako su skupljeni.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Skrolovanje do komentara'; code-example-end]

Da biste takođe otvorili polje za odgovor tog komentara i postavili kursor u njega, postavite *openReply* na true:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Otvaranje polja za odgovor komentara'; code-example-end]

*openReply* nema efekta bez *jumpToId*. Polje za odgovor se ne otvara ako na komentar nije moguće odgovoriti, na primer kada je komentar zaključan, nit je zatvorena ili je vidžet u režimu samo za čitanje.