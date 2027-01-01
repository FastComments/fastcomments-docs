Le cache de page WordPress VIP stocke les réponses `200` pendant 30 minutes par défaut ([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)). Le widget FastComments est rendu dans le navigateur du visiteur : le HTML mis en cache contient un élément `<div id="fastcomments-widget">` et un script qui se charge depuis `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` pour les comptes UE). Pour les visiteurs qui ne sont pas connectés à WordPress, la configuration du widget dans la page identifie uniquement l'article, de sorte que la même page mise en cache peut être servie à tous. Les nouveaux commentaires apparaissent sans purge du cache.

#### Utilisateurs connectés et SSO

Lorsque l'option SSO du plugin est activée, chaque page inclut une charge utile SSO pour l'utilisateur WordPress connecté. Les requêtes des utilisateurs WordPress connectés contournent le cache de page, de sorte qu'une page contenant la charge utile SSO d'un utilisateur n'est pas servie à un autre visiteur.

La même règle s'applique à la page de configuration du plugin et à ses requêtes API REST, qui sont envoyées avec le cookie de connexion de l'administrateur.

#### Purge du cache après la configuration

Les pages mises en cache avant que la configuration de FastComments ne soit terminée contiennent la section de commentaires précédente du thème jusqu'à l'expiration de leur entrée de cache. Pour mettre à jour immédiatement des pages spécifiques, utilisez l'un des [outils de purge du cache de page](https://docs.wpvip.com/how-tos/flush-the-page-cache/) :

- Barre d'outils d'administration WordPress : ouvrez l'article tout en étant connecté et cliquez sur `Purge Page Cache`.
- Administration WordPress : allez dans `VIP > Purge Cache`, sélectionnez `Purge a specific URL` et saisissez l'URL complète.
- Tableau de bord VIP : sélectionnez l'environnement, allez dans `Performance > Cache`, saisissez jusqu'à 4 000 URL, une par ligne, et sélectionnez `Purge`.
- VIP-CLI : passez les URL à `cache purge-url` :

[inline-code-attrs-start title = 'Purger des articles avec VIP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` propose également une option pour purger le cache de tout le site. WordPress VIP avertit qu'une purge complète peut entraîner une instabilité temporaire et des problèmes de performance. Les pages mises en cache sont mises à jour dans les 30 minutes sans cela.