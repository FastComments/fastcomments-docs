Les commentaires sont modérés sur la page FastComments [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) au lieu de l'écran `Comments` dans l'administration WordPress. La page du plugin FastComments dans l'administration WordPress y renvoie. La référence complète est le [guide de modération](/guide-moderation.html).

#### Choisir le niveau de vérification

Le nombre de commentaires nécessitant une vérification dépend des paramètres d'approbation sur la page [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings) :

- `Automatically Approve Comments` affiche les commentaires dès qu'ils sont publiés, sauf s'ils sont détectés comme spam. Avec ce paramètre désactivé, chaque commentaire est masqué jusqu'à ce qu'un modérateur l'approuve.
- `Only Auto Approve For Approved Users` nécessite l'approbation du premier commentaire d'un commentateur uniquement. Une fois que l'un de ses commentaires a été approuvé, ses commentaires suivants sont affichés sans vérification.
- `Only Auto Approve Verified Comments` nécessite une approbation uniquement pour les commentaires des commentateurs qui n'ont pas vérifié leur adresse e-mail.
- `Automatically Un-Approve Flagged Comments` masque un commentaire après qu'il a été signalé par le nombre de lecteurs que vous avez défini, afin que les lecteurs puissent retirer un commentaire avant qu'un modérateur ne le voie.

Ces paramètres sont décrits dans [How Approvals Work](/guide-moderation.html#moderation-approvals) et [Flagging](/guide-moderation.html#flagging).

#### Traiter la file d'attente

- Les actions groupées permettent d'approuver, de supprimer, de marquer comme spam ou de marquer comme vérifiés tous les commentaires sélectionnés. `Select All` peut être étendu à tous les commentaires correspondant au filtre actuel, et pas seulement aux commentaires de la page actuelle. Voir [Bulk Actions](/guide-moderation.html#bulk-actions).
- Un commentateur peut être banni depuis n'importe lequel de ses commentaires, par adresse e-mail ou par adresse IP, de manière permanente ou avec un shadow ban. Voir [Banning Users](/guide-moderation.html#banning-users).
- La page de modération dispose de [raccourcis clavier](/guide-moderation.html#keyboard-shortcuts), de [filtres](/guide-moderation.html#filters) et d'une [recherche](/guide-moderation.html#search).
- Les grossièretés sont masquées automatiquement à l'aide d'une liste noire de mots que vous pouvez modifier. Voir [Masking Profanity](/guide-moderation.html#profanity-mask).

Les actions de modération s'appliquent immédiatement aux visiteurs qui ont la page ouverte. Le cache WP Engine n'a pas besoin d'être vidé, car les commentaires ne font pas partie du HTML mis en cache.

#### Modérer par e-mail

Les administrateurs et les modérateurs peuvent recevoir un e-mail récapitulatif quotidien, hebdomadaire ou mensuel. Le récapitulatif liste les trois commentaires les plus récents nécessitant une vérification. Chacun d'eux comporte des liens pour l'approuver, le marquer comme spam ou l'ouvrir pour y répondre, sans avoir à se connecter au préalable. La fréquence est définie sur la page [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications). Voir [Moderation Via Email](/guide-moderation.html#moderation-via-email).

Ces e-mails sont envoyés par FastComments et n'utilisent pas la configuration e-mail du site WordPress.

#### Modérer depuis l'article

Un modérateur connecté peut agir sur un commentaire depuis le fil de commentaires de l'article lui-même : épingler, modifier, supprimer, supprimer et bannir le commentateur, approuver ou masquer, et marquer comme spam ou non-spam. `Close Thread` dans le menu en haut de la zone de commentaires empêche les nouveaux commentaires sur cet article. Voir [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget).

Un article avec `Allow comments` désactivé dans l'éditeur WordPress affiche ses commentaires existants en lecture seule.

#### Partager le travail

- Les modérateurs sont ajoutés avec un nom et une adresse e-mail sur la page [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators). Ils n'ont pas besoin d'un compte WordPress sur le site WP Engine. Voir [Adding Moderators](/guide-moderation.html#moderators-adding).
- Lorsque l'option SSO du plugin est activée, les utilisateurs WordPress sont connectés au widget de commentaires avec leur compte WordPress. Ajoutez vos administrateurs WordPress à [Users & Administrators](https://fastcomments.com/auth/my-account/users) et vos modérateurs à Comment Moderators avec les mêmes adresses e-mail.
- La page des modérateurs affiche, pour chaque modérateur, le nombre de commentaires approuvés, vérifiés, supprimés, modifiés et marqués comme spam, ainsi que le nombre d'utilisateurs bannis. Voir [Moderator Stats](/guide-moderation.html#moderator-stats).
- [Moderation Groups](/guide-moderation.html#moderation-groups) limitent les commentaires qu'un modérateur peut voir.

#### Modération automatisée et gérée

[AI Agents](/guide-ai-agents.html) répondent à des événements tels qu'un nouveau commentaire ou un seuil de signalement et peuvent marquer comme spam, bannir des utilisateurs et rédiger des réponses. Chaque agent démarre en mode dry run, dans lequel il enregistre les actions qu'il entreprendrait sans les effectuer.

[Human Moderation Services](/guide-moderation.html#human-moderation-services) est la modération de votre file d'attente par des modérateurs FastComments selon vos directives.