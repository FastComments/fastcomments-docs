[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Sæt *jumpToId* til id'et på en kommentar for at scrolle til den kommentar, når widget'en indlæses. Widget'en indlæser siden, som kommentaren er på, og udvider svarene over den, hvis de er kollapset.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Scrolling til en kommentar'; code-example-end]

For også at åbne svarboksen for den pågældende kommentar og placere markøren i den, sæt *openReply* til true:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Åbning af svarboksen for en kommentar'; code-example-end]

*openReply* har ingen effekt uden *jumpToId*. Svarboksen åbnes ikke, hvis der ikke kan svares på kommentaren, for eksempel når kommentaren er låst, tråden er lukket, eller widget'en er skrivebeskyttet.