Une fois la configuration de FastComments terminée, les commentaires ne sont plus soumis à WordPress. Le widget envoie chaque commentaire depuis le navigateur du visiteur vers FastComments, où il est vérifié contre le spam avant d'être affiché.

#### Points d'accès natifs des commentaires WordPress

Le plugin bloque les deux méthodes natives de soumission d'un commentaire à WordPress. Les requêtes vers `wp-comments-post.php` et la création de commentaires via l'API REST de WordPress sont rejetées avec une réponse `403`. Les bots qui publient directement sur ces points d'accès n'ajoutent plus de lignes à la table `wp_comments`.

Les plugins anti-spam qui filtrent le formulaire de commentaires natif de WordPress, comme Akismet, ne vérifient pas les commentaires publiés via FastComments. Le filtrage du spam est effectué par FastComments à la place.

#### Commentaires importés depuis WordPress

L'importation effectuée lors de la configuration conserve le statut que chaque commentaire avait dans WordPress :

- Les commentaires marqués comme spam dans WordPress sont importés comme spam et restent masqués.
- Les commentaires en attente de modération sont importés comme non approuvés et restent masqués.
- Les commentaires dans la corbeille ne sont pas importés.

#### Détection du spam

La détection du spam est activée par défaut et s'exécute lorsqu'un commentaire est publié. Un commentaire détecté comme spam est masqué jusqu'à ce qu'un modérateur le marque `Not Spam`. Les commentaires des administrateurs et des modérateurs ne sont pas vérifiés.

Le détecteur apprend de la modération. Marquer un commentaire `Spam`, ou marquer un commentaire détecté `Not Spam`, l'entraîne. Le paramètre `Spam Filter` sélectionne le détecteur utilisé :

- `Naïve Bayes (Shared)` : un classificateur entraîné par tous les comptes FastComments.
- `Naïve Bayes (Isolated)` : un classificateur entraîné uniquement par les actions de modération de votre compte.
- `LLM` : un grand modèle de langage. Cette option est disponible sur Flex, où elle est facturée selon les tokens utilisés, et sur Unlimited, où elle est incluse.

FastComments conserve également un facteur de confiance pour chaque commentateur du site, basé sur des facteurs tels que la durée pendant laquelle il commente, le nombre de commentaires qu'il a publiés et si ses commentaires ont été épinglés. Le filtre anti-spam est moins strict pour les commentateurs ayant un facteur de confiance élevé.

Les détecteurs et le facteur de confiance sont décrits dans [Détection du spam](/guide-moderation.html#spam-detection).

#### Paramètres pour un volume élevé de spam

Les paramètres suivants se trouvent sur la page [Paramètres de modération des commentaires](https://fastcomments.com/auth/my-account/moderate-comments/settings) :

- `Block Spam` rejette un commentaire qui semble être du spam et demande au commentateur de le modifier. Le commentaire n'est pas enregistré et n'entre pas dans la file de modération.
- `How to Handle Repeat Comments` permet d'autoriser les commentaires répétés, de les bloquer, ou de les marquer comme spam et de les mettre en attente de modération.
- `Only Auto Approve Verified Comments` masque les commentaires des commentateurs qui n'ont pas vérifié leur adresse e-mail jusqu'à ce qu'un modérateur les approuve.
- `Automatically Remove Unverified Comments` supprime les commentaires qui restent non vérifiés après une période que vous choisissez. Les commentaires non vérifiés qu'un modérateur a approuvés sont conservés.
- `Automatically Send Profane Comments to Spam` masque les commentaires qui correspondent à la liste noire de mots et les marque comme spam, au lieu de masquer les mots correspondants.

#### Spam et cache de page

Les commentaires sont chargés par le widget dans le navigateur et ne font pas partie du HTML mis en cache par WP Engine. Un commentaire marqué comme spam ou supprimé disparaît de la page sans qu'il soit nécessaire de vider le cache.