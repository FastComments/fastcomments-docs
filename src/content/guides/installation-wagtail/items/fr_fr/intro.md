Ce guide ajoute le widget de commentaires en direct FastComments à un site Wagtail. Le code du widget est placé dans un template Django que les templates de pages incluent, de sorte que chaque page Wagtail obtient son propre fil de commentaires.

La fonctionnalité de commentaires incluse avec Wagtail est destinée aux éditeurs travaillant dans l'admin et n'ajoute pas de commentaires au site public. Voir [Wagtail Admin Comments](#wagtail-admin-comments).

L'installation nécessite un accès aux templates du projet. Le paramètre optionnel par page nécessite également une modification du modèle de page et une migration de base de données.

Ce guide nécessite un compte FastComments. [Vous pouvez créer un compte ici.](https://fastcomments.com/auth/tenant-signup?packageId=flex)