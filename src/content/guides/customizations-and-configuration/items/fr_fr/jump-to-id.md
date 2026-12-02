[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Définissez *jumpToId* sur l'identifiant d'un commentaire pour faire défiler jusqu'à ce commentaire au chargement du widget. Le widget charge la page où se trouve le commentaire et développe les réponses au-dessus de celui-ci si elles sont repliées.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Défilement vers un commentaire'; code-example-end]

Pour ouvrir également la zone de réponse de ce commentaire et y placer le curseur, définissez *openReply* sur true :

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Ouverture de la zone de réponse d\'un commentaire'; code-example-end]

*openReply* n'a aucun effet sans *jumpToId*. La zone de réponse ne s'ouvre pas si le commentaire ne peut pas recevoir de réponse, par exemple lorsque le commentaire est verrouillé, que le fil de discussion est fermé ou que le widget est en lecture seule.