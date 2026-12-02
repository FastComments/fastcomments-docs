Les scripts sont chargés au démarrage de Hexo. Si `hexo server` est déjà en cours d'exécution, arrêtez-le et redémarrez-le afin qu'il charge `scripts/fastcomments.js` :

[inline-code-attrs-start title = 'Démarrer le serveur local'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

Ouvrez un article à l'adresse `http://localhost:4000/` pour vérifier que le widget de commentaires apparaît sous le contenu de l'article.

Lorsque le widget apparaît comme prévu, générez et déployez le site avec votre flux de travail habituel, par exemple :

[inline-code-attrs-start title = 'Générer et déployer'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` supprime le fichier de cache et les fichiers précédemment générés, afin que tous les articles soient régénérés avec le nouveau script.