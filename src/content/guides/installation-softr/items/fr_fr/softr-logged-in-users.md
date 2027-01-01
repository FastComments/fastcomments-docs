Les extraits de code de ce guide ne connectent pas FastComments aux comptes utilisateurs Softr. Les visiteurs connectés à l'application Softr ne sont pas automatiquement connectés à FastComments.

Softr documente un objet `window.logged_in_user` pour le code personnalisé, avec les propriétés `softr_user_email` et `softr_user_full_name`. Ces valeurs sont lues dans le navigateur et ne constituent pas une preuve de l'identité du visiteur.

La connexion sécurisée des comptes utilisateurs nécessite une authentification unique (SSO) avec une charge utile signée sur un serveur. Consultez la [Documentation SSO](/guide-customizations-and-configuration.html#sso).

Ne placez pas un secret d'API FastComments dans un bloc Custom Code. Le code du bloc est envoyé au navigateur de chaque visiteur de la page.