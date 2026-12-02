[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Задайте *jumpToId* на id на коментар, за да се превърти към този коментар при зареждане на уиджета. Уиджетът зарежда страницата, на която се намира коментарът, и разгъва отговорите над него, ако са свити.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Превъртане към коментар'; code-example-end]

За да отворите и полето за отговор на този коментар и да поставите курсора в него, задайте *openReply* на true:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Отваряне на полето за отговор на коментар'; code-example-end]

*openReply* няма ефект без *jumpToId*. Полето за отговор не се отваря, ако към коментара не може да се отговори, например когато коментарът е заключен, нишката е затворена или уиджетът е в режим само за четене.