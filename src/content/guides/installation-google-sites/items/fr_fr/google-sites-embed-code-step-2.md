Collez le code suivant dans la zone de code d'intégration, puis cliquez sur **Suivant** et **Insérer**.

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'Code FastComments pour Google Sites'; code-example-end]

Modifiez les deux valeurs mises en surbrillance pour chaque page :

- `urlId` identifie le fil de commentaires. Utilisez une valeur différente sur chaque page, par exemple `'about-page'` ou `'contact-page'`. Les pages qui utilisent le même `urlId` affichent le même fil.
- `url` est l'adresse publiée de la page. Elle est utilisée pour les liens vers la page, par exemple dans les e-mails de notification.

Google Sites exécute le code d'intégration dans un cadre séparé servi depuis un domaine Google, et non à l'adresse de la page de votre site. Sans `urlId`, le widget utilise l'adresse de ce cadre, qui change entre les chargements de page, de sorte que le fil ne pourrait pas être retrouvé. Définissez `urlId` dans chaque intégration.