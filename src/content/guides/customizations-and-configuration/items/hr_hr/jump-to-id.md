[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Postavite *jumpToId* na id komentara kako bi se prilikom učitavanja widgeta skrolalo do tog komentara. Widget učitava stranicu na kojoj se komentar nalazi i proširuje odgovore iznad njega ako su skriveni.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Skrolanje do komentara'; code-example-end]

Da biste također otvorili okvir za odgovor na taj komentar i postavili kursor u njega, postavite *openReply* na true:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Otvaranje okvira za odgovor na komentar'; code-example-end]

*openReply* nema učinka bez *jumpToId*. Okvir za odgovor se ne otvara ako se na komentar ne može odgovoriti, na primjer kada je komentar zaključan, nit je zatvorena ili je widget u načinu rada samo za čitanje.