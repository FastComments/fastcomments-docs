Chaque page possède son propre fil de commentaires. Par défaut, le widget identifie le fil par l'URL de la page, de sorte que le même code peut être collé sur plusieurs pages personnalisées.

Modifier le slug de la page, ou connecter un domaine personnalisé au site, change l'URL de la page. La page affiche alors un nouveau fil vide. Pour conserver le même fil lorsque l'URL change, définissez `urlId` sur une valeur fixe :

[code-example-start config = {urlId: 'podpage-community'}; linesToHighlight = [6]; title = 'Code FastComments Podpage avec un identifiant de fil fixe'; code-example-end]

Utilisez une valeur `urlId` différente sur chaque page. Les pages avec la même valeur affichent les mêmes commentaires. Définissez la valeur avant que la page ne reçoive des commentaires, car les commentaires laissés sous l'URL de la page n'apparaissent pas sous un nouveau `urlId`.

Consultez la [documentation de urlId](/guide-customizations-and-configuration.html#url-id) pour plus d'informations.