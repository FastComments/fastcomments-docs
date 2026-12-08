Voici la version « trop long, pas lu » des instructions Joomla.

1. Téléchargez `pkg_fastcomments-<version>.zip` depuis la [dernière version](https://github.com/FastComments/fastcomments-joomla/releases/latest).
2. Dans l'administration Joomla, allez dans `System > Install > Extensions` et téléversez le fichier ZIP.
3. Suivez le lien dans le message de confirmation vers les paramètres du plugin. Le plugin est activé lors de l'installation.
4. Saisissez votre Tenant ID depuis [Settings > API/SSO](https://fastcomments.com/auth/my-account/api) ([EU](https://eu.fastcomments.com/auth/my-account/api)) et enregistrez.
5. Ouvrez n'importe quel article de votre site. Les commentaires apparaissent sous le contenu.

Pour connecter les utilisateurs Joomla aux commentaires, saisissez également votre API Secret et définissez **SSO Mode** sur **Secure**. Le paquet installe aussi quatre modules (Widget, Recent Comments, Recent Discussions et Top Pages) que vous pouvez placer dans n'importe quelle position de template.

Le code source et les versions sont disponibles sur [github.com/FastComments/fastcomments-joomla](https://github.com/FastComments/fastcomments-joomla).