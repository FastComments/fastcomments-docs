Ce guide ajoute le widget de commentaires en direct FastComments aux articles d'un site de base de connaissances Document360, en utilisant le paramètre JavaScript personnalisé du site.

Un site de base de connaissances Document360 est une application monopage. Lorsqu'un lecteur ouvre un autre article, seul le contenu de l'article est remplacé, et la page ne se recharge pas. Le code de ce guide s'exécute sur l'événement `articleload` de Document360, afin que chaque article affiche son propre fil de commentaires.

L'ajout de JavaScript personnalisé nécessite un compte utilisateur avec un accès de niveau administrateur au portail de la base de connaissances.

Document360 dispose d'intégrations intégrées pour les systèmes de commentaires Disqus et Commento. Si l'un d'eux est activé, désactivez-le comme décrit dans [Étape 1](#document360-turn-off-existing-comments).

Ce guide nécessite un compte FastComments. [Vous pouvez créer un compte ici.](https://fastcomments.com/auth/tenant-signup?packageId=flex)