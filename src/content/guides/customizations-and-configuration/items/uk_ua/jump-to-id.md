[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Встановіть *jumpToId* на id коментаря, щоб прокрутити до цього коментаря під час завантаження віджета. Віджет завантажує сторінку, на якій знаходиться коментар, і розгортає відповіді над ним, якщо вони згорнуті.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Прокрутка до коментаря'; code-example-end]

Щоб також відкрити поле відповіді цього коментаря та розмістити в ньому курсор, встановіть *openReply* на true:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Відкриття поля відповіді коментаря'; code-example-end]

*openReply* не має ефекту без *jumpToId*. Поле відповіді не відкриється, якщо на коментар не можна відповісти, наприклад, коли коментар заблоковано, гілку закрито або віджет працює в режимі лише для читання.