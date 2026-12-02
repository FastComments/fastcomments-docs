[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Defina *jumpToId* com o id de um comentário para rolar até esse comentário quando o widget carregar. O widget carrega a página em que o comentário está e expande as respostas acima dele se estiverem recolhidas.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Rolando até um Comentário'; code-example-end]

Para também abrir a caixa de resposta desse comentário e posicionar o cursor nela, defina *openReply* como true:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Abrindo a Caixa de Resposta de um Comentário'; code-example-end]

*openReply* não tem efeito sem *jumpToId*. A caixa de resposta não abre se o comentário não puder receber respostas, por exemplo, quando o comentário está bloqueado, o tópico está fechado ou o widget é somente leitura.