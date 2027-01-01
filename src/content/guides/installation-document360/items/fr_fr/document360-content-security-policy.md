Document360 dispose d'un paramètre facultatif de Content Security Policy (CSP) qui limite les ressources externes que le site de la base de connaissances peut charger. S'il est activé, ajoutez les domaines FastComments à la politique. S'il n'est pas activé, aucun changement n'est nécessaire.

1. Dans le portail de la base de connaissances, allez dans `Settings` > `Knowledge base site` > `Security`.
2. Ajoutez `https://cdn.fastcomments.com` au champ `Script source`.
3. Ajoutez `https://fastcomments.com` au champ `Frame source`.
4. Cliquez sur `Save`.

Séparez plusieurs domaines dans un champ par des virgules.

Pour les comptes FastComments dans la région UE, utilisez `https://cdn-eu.fastcomments.com` et `https://eu.fastcomments.com` à la place.

Si le widget n'apparaît pas, ouvrez la console de développement du navigateur sur une page d'article et recherchez les messages mentionnant `Content-Security-Policy`.