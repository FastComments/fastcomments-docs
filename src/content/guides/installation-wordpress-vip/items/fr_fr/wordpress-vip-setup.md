Exécutez la configuration sur l'environnement de production, car sa base de données contient les commentaires actuels du site.

Dans l'administration WordPress, cliquez sur `FastComments` dans le menu. La configuration nécessite un utilisateur disposant de la capacité `manage_options`, comme un administrateur. Elle demande si votre compte se trouve dans l'UE, connecte le site à un compte FastComments et peut importer les commentaires WordPress existants du site. Laissez la page de configuration ouverte jusqu'à la fin de l'importation. Chaque étape de la configuration est décrite dans le [guide WordPress](/guide-installation-wordpress.html).

Si le site n'a pas encore été lancé, définissez son domaine personnalisé comme domaine principal avant d'exécuter la configuration. Le plugin enregistre l'adresse du site lors de sa connexion, et un changement d'adresse ultérieur met la synchronisation en pause jusqu'à ce qu'un administrateur la confirme. Voir [Environnements et synchronisation des données](#wordpress-vip-environments).

#### Commentaires WordPress natifs

Une fois la configuration terminée, le widget FastComments est affiché à la place de la section de commentaires du thème. Les requêtes vers `wp-comments-post.php` et la création de commentaires via l'API REST de WordPress sont rejetées avec une réponse `403`. Les commentaires sont modérés dans FastComments, et l'élément `Comments` du menu d'administration WordPress est remplacé par `FastComments`.

Les plugins anti-spam qui filtrent le formulaire de commentaires WordPress natif, comme Akismet, ne vérifient pas les commentaires publiés via FastComments. FastComments dispose de sa propre [détection de spam](/guide-moderation.html#spam-detection).

Un article avec `Allow comments` désactivé dans WordPress affiche ses commentaires existants en lecture seule si le thème génère son modèle de commentaires pour cet article.