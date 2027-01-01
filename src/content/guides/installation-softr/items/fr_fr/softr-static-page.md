Ces étapes s'appliquent aux applications Softr Classic.

1. Ouvrez l'application dans Softr Studio et accédez à la page qui doit contenir des commentaires.
2. Ajoutez un bloc, sélectionnez `Static`, puis `Custom code`.
3. Ouvrez les paramètres du bloc et collez le code suivant :

[code-example-start config = {}; title = 'Code FastComments pour Softr'; code-example-end]

Si vous êtes connecté à FastComments, l'extrait ci-dessus contient votre ID de tenant. Si l'ID de tenant dans l'extrait est `demo`, connectez-vous et rechargez cette page, ou remplacez `demo` par votre ID de tenant.

Cliquez sur `Preview` pour vérifier la page, puis publiez l'application.

Le widget identifie le fil de commentaires par l'URL de la page, de sorte que le même code peut être ajouté à plusieurs pages statiques et chaque page possède son propre fil. Pour une page contenant un bloc Item Details, utilisez plutôt le code [item details](#softr-item-details).