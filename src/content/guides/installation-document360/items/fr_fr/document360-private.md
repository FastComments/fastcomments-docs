Les paramètres d'accès lecteur `Private` et `Mixed` de Document360 contrôlent qui peut ouvrir un article. Ils ne contrôlent pas l'accès à ses commentaires, qui sont stockés dans FastComments. Par défaut, les données de commentaires dans FastComments sont publiquement accessibles.

Le code de ce guide ne transmet pas le lecteur connecté de Document360 à FastComments. Les lecteurs d'une base de connaissances privée commentent de la même manière que les lecteurs d'une base publique.

FastComments peut authentifier les commentateurs avec Single Sign-On (SSO) et peut restreindre la lecture et l'écriture de commentaires aux utilisateurs SSO. Le SSO sécurisé nécessite un serveur qui crée une charge utile signée pour chaque utilisateur. FastComments ne fournit pas d'intégration SSO prête à l'emploi pour Document360.

Consultez la [documentation SSO](/guide-customizations-and-configuration.html#sso) et [Require SSO To View Comments](/guide-customizations-and-configuration.html#sso-require-to-view-comments).