#### Comment les commentaires apparaissent dans vos cours

Une fois l'intégration LTI activée et l'application externe installée, FastComments fonctionne automatiquement en fonction des placements que vous avez configurés :

#### Vue Devoir

Si le placement **Assignment View** est activé, les commentaires apparaissent automatiquement sous chaque devoir du cours. Les étudiants et les instructeurs voient une section de commentaires en fil de discussion lorsqu'ils consultent un devoir. Aucune configuration supplémentaire n'est nécessaire pour chaque devoir.

Chaque devoir dispose de son propre fil de commentaires séparé.

#### Bouton de l'éditeur de contenu enrichi

Si le placement **Editor Button** est activé, les instructeurs peuvent ajouter FastComments à tout contenu utilisant l'éditeur de contenu enrichi :

1. Modifiez une **Page**, un **Quiz** ou une **Annonce**.
2. Dans la barre d'outils de l'éditeur de contenu enrichi, cliquez sur le bouton **FastComments**.
3. Choisissez un style de commentaires : **Comments**, **Collab Chat** ou **Collab Chat + Comments**. Pour les styles Collab Chat, donnez un titre à la lecture et collez son texte. Voir [Styles de commentaires](#canvas-lms-commenting-styles).
4. Cliquez sur **Add**. FastComments est intégré au contenu.
5. Enregistrez la page.

Lorsque les étudiants consultent la page, FastComments intégré se charge avec un fil unique à cette page.

#### Modules

Les instructeurs peuvent également ajouter FastComments comme élément de module, ce qui est la manière habituelle d'assigner une lecture Collab Chat :

1. Ouvrez la page **Modules** du cours.
2. Cliquez sur **+** sur un module pour ajouter un élément, et choisissez **External Tool**.
3. Cliquez sur **FastComments** dans la liste.
4. Choisissez un style de commentaires, et pour Collab Chat, donnez un titre à la lecture et collez son texte. Cliquez sur **Add**.
5. Cliquez sur **Add Item**. Publiez l'élément lorsque vous êtes prêt à le rendre visible pour les étudiants.

Canvas affiche le titre de la page de l'élément de module à partir du titre de la lecture. Les étudiants ouvrent l'élément et voient la lecture, avec Collab Chat attaché à celle-ci.

**FastComments n'apparaît pas sous External Tool ?** Le placement d'élément de module a été ajouté en décembre 2026. Canvas lit les placements d'un outil lorsque la Developer Key est enregistrée, donc les clés créées avant cette date n'offrent que les placements Assignment View et Editor Button. Un administrateur Canvas peut l'ajouter en ouvrant **Admin > Developer Keys**, en modifiant la clé FastComments, et en l'enregistrant à nouveau afin que Canvas recharge la configuration depuis votre URL de configuration. Si FastComments a été installé via Dynamic Registration avant cette date, <a href="https://fastcomments.com/auth/my-account/help" target="_blank">contactez-nous</a> et nous vous aiderons à ajouter le placement. En attendant, le bouton Editor Button offre déjà tous les styles de commentaires.

#### SSO automatique

Dans chaque placement, les étudiants sont connectés via leur compte Canvas automatiquement. Les noms, e-mails et avatars sont synchronisés via le lancement LTI, aucune connexion séparée n'est nécessaire.

#### Restreindre l'accès public (recommandé)

Par défaut, les données de commentaires FastComments sont lisibles publiquement. Quiconque peut deviner l'URL d'un fil ou un point de terminaison API peut consulter ses commentaires, même en dehors de Canvas. Pour les discussions de cours, vous voudrez presque certainement restreindre la consultation aux seuls étudiants inscrits.

Ouvrez votre <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">page de personnalisation du widget</a> et créez une règle avec **Require SSO To View Comments** activé, puis définissez le niveau de sécurité sur **Secure SSO** afin que les fils ne puissent être chargés que via le lancement LTI signé.

Voir [Protéger les fils de commentaires avec l'authentification unique](/guide-customizations-and-configuration.html#sso-require-to-view-comments) pour le guide complet, y compris comment limiter la règle à un seul domaine ou à une seule page.