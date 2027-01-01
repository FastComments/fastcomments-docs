1. Dans le tableau de bord Podpage, allez dans `Pages` et ouvrez la page personnalisée qui doit contenir des commentaires. Pour créer une nouvelle page, allez dans `Pages` > `Add Custom Page` et saisissez un `Page Title`.
2. Dans l'éditeur de contenu de la page, cliquez sur le bouton `<>` pour passer à la vue du code source HTML.
3. Collez le code suivant à l'endroit où les commentaires doivent apparaître, par exemple après le dernier paragraphe de la page :

[code-example-start config = {}; title = 'Code FastComments pour Podpage'; code-example-end]

4. Cliquez sur `Save`.
5. Consultez la page sur votre site web pour confirmer que le widget de commentaires apparaît.

Si vous êtes connecté à FastComments, l'extrait ci-dessus contient votre ID de tenant. Si l'ID de tenant dans l'extrait est `demo`, connectez-vous et rechargez cette page, ou remplacez `demo` par votre ID de tenant.

Si le `Draft Mode` est activé dans l'éditeur de page, les modifications apportées à une page existante sont enregistrées dans un brouillon. Cliquez sur `Publish` pour les rendre visibles aux visiteurs.

L'extrait contient à la fois l'élément dans lequel le widget s'affiche et le script qui le charge. Rien ne doit être ajouté au champ `Custom Javascript Code` de la page, ni au panneau `Custom Code` global du site dans `Design` > `Advanced Design`.