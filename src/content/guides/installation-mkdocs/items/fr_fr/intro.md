Ce guide ajoute le widget de commentaires en direct FastComments à un site de documentation construit avec MkDocs.

MkDocs n'inclut pas de système de commentaires. Le widget est ajouté via le paramètre `theme.custom_dir`, qui remplace des modèles individuels du thème à partir d'un dossier de votre projet. Le thème installé n'est pas modifié.

Les instructions dépendent du thème défini dans `mkdocs.yml` :

- Pour Material for MkDocs (`name: material`), commencez par [Étape 1 : Configurer le dossier d'overrides](#mkdocs-material-step-1).
- Pour les thèmes inclus avec MkDocs (`name: mkdocs` et `name: readthedocs`), consultez [Ajouter des commentaires aux thèmes mkdocs et readthedocs](#mkdocs-built-in-themes).

Les mainteneurs de Material for MkDocs ont annoncé que le thème atteindra sa fin de vie le 5 mai 2027 ([Upcoming changes](https://zensical.org/upcoming-changes/#material-for-mkdocs)). Les étapes de ce guide s'appliquent à la version 9.

Ce guide nécessite un compte FastComments. [Vous pouvez créer un compte ici.](https://fastcomments.com/auth/tenant-signup?packageId=flex)