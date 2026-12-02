Un widget HTML placé dans l'en-tête ou le pied de page d'un site Duda apparaît sur toutes les pages du site.

Ouvrez le site dans l'éditeur Duda. Dans le panneau latéral, cliquez sur `Add`, puis sur `Elements`. Recherchez `HTML`, puis faites glisser le widget HTML dans une ligne ou une colonne du pied de page du site.

Faites un clic droit sur le widget et sélectionnez `Edit Content`. En mode flex ou dans Editor 2.0, ouvrez l'éditeur de contenu depuis le menu flottant du widget. Collez le code suivant dans l'éditeur de contenu :

[code-example-start config = {}; title = 'Code FastComments Duda pour toutes les pages'; code-example-end]

Publiez le site. Chaque page possède son propre fil de commentaires, car le widget identifie le fil via l'URL de la page.

Le widget apparaît également sur les pages où les commentaires ne sont pas souhaités, comme une page de contact. Pour afficher les commentaires uniquement sur certaines pages, utilisez plutôt la méthode [page spécifique](#duda-page-step-1).