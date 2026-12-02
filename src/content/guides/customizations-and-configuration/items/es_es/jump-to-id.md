[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Establece *jumpToId* con el id de un comentario para desplazarte a ese comentario cuando el widget cargue. El widget carga la página donde se encuentra el comentario y expande las respuestas superiores si están colapsadas.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Desplazarse a un Comentario'; code-example-end]

Para abrir también el cuadro de respuesta de ese comentario y colocar el cursor en él, establece *openReply* en true:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Abrir el Cuadro de Respuesta de un Comentario'; code-example-end]

*openReply* no tiene efecto sin *jumpToId*. El cuadro de respuesta no se abre si no se puede responder al comentario, por ejemplo cuando el comentario está bloqueado, el hilo está cerrado o el widget es de solo lectura.