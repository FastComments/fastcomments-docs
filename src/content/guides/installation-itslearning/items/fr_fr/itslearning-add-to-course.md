Les applications itslearning étendent le menu **Ajouter** d'un cours, et les ressources créées avec une application peuvent être ajoutées à un plan.

#### Ajouter FastComments à un plan

1. Ouvrez le cours et cliquez sur le titre du plan. Si le plan n'est pas sur la page d'accueil du cours, trouvez-le sous l'onglet **Plans**.
2. Dans la section **Ressources et activités**, cliquez sur **Ajouter**.
3. Cliquez sur **Tout afficher** pour lister tous les types de ressources disponibles.
4. Sélectionnez **FastComments**.
5. Dans le paramètre **Visibilité** du plan et les paramètres de la ressource, activez **Visible pour les étudiants**.

Les ressources ajoutées depuis l'onglet **Ressources** du cours au lieu d'un plan ne sont pas ajoutées à un plan.

#### Identité du fil de discussion

Chaque ressource FastComments possède son propre fil de commentaires, identifié par l'ID du lien de ressource LTI.
#### Restreindre l'accès public (recommandé)

Par défaut, les données de commentaires FastComments sont lisibles publiquement. Quiconque peut deviner l'URL d'un fil ou un point d'accès API peut consulter ses commentaires, même en dehors d'itslearning. Pour les discussions de cours, restreignez la consultation aux utilisateurs qui lancent FastComments depuis itslearning.

Ouvrez votre <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">page de personnalisation du widget</a> et créez une règle avec **Require SSO To View Comments** activé, puis définissez le niveau de sécurité sur **Secure SSO** afin que les fils ne puissent être chargés que via le lancement LTI signé.

Consultez [Protéger les fils de commentaires avec l'authentification unique](/guide-customizations-and-configuration.html#sso-require-to-view-comments) pour le guide complet, y compris comment limiter la règle à un seul domaine ou à une seule page.