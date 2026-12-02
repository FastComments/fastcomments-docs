Les commentaires de blog HubSpot sont activés ou désactivés par blog dans les paramètres du blog. Désactivez-les avant d'ajouter FastComments afin que les articles n'affichent pas deux formulaires de commentaires.

1. Dans votre compte HubSpot, cliquez sur l'icône des paramètres dans la barre de navigation supérieure.
2. Dans la barre latérale gauche, allez à `Content` > `Blog`.
3. Si le compte possède plusieurs blogs, sélectionnez le blog dans le menu déroulant `Current view`.
4. Cliquez sur l'onglet `Comments`.
5. Désactivez le commutateur `Turn on commenting`.
6. Cliquez sur `Save`.

La modification des paramètres du blog nécessite l'autorisation Website settings dans HubSpot.

Les modèles d'articles de blog HubSpot affichent le module de commentaires natif dans un bloc `{% if group.allow_comments %}`, de sorte que le formulaire de commentaires natif n'est plus affiché une fois les commentaires désactivés pour le blog.