PressCACHE est le cache de pages basé sur NGINX de Pagely. Le widget FastComments est rendu dans le navigateur du visiteur : le HTML mis en cache contient un élément `<div id="fastcomments-widget">` et un script chargé depuis `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` pour les comptes UE). Pour les visiteurs qui ne sont pas connectés à WordPress, la configuration du widget dans la page identifie uniquement l'article, de sorte que la même page mise en cache peut être servie à tous. Les nouveaux commentaires apparaissent sans purge du cache.

#### Purger le cache après l'activation

Les pages mises en cache avant l'activation du plugin contiennent encore l'ancienne section de commentaires du thème. PressCACHE [purge automatiquement les pages concernées](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work) lorsqu'un article est modifié ou publié, mais l'activation d'un plugin ne modifie aucun article. Purgez toutes les pages mises en cache une fois la configuration de FastComments terminée, en utilisant l'une des méthodes décrites dans les [instructions de purge](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site) de Pagely :

- Administration WordPress : cliquez sur `Pagely`, puis sur `App Dashboard`, et appuyez sur `Purge All Caches + CDN`.
- Panneau de contrôle Atomic : cliquez sur `Apps` dans le menu de gauche, sélectionnez l'application, cliquez sur l'icône CDN sous le nom de l'application, puis cliquez sur `Purge Cache`. La date `Last Purged` est mise à jour à l'heure actuelle.
- WP-CLI via SSH, depuis le répertoire racine du site ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)) :

[inline-code-attrs-start title = 'Purger le cache de pages et le CDN de Pagely'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### Utilisateurs connectés et SSO

Lorsque l'option SSO du plugin est activée, chaque page inclut une charge utile SSO pour l'utilisateur WordPress connecté. PressCACHE ne sert pas les pages mises en cache aux visiteurs connectés à WordPress ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), de sorte qu'une page contenant la charge utile SSO d'un utilisateur n'est pas servie à un autre visiteur.

Pagely peut configurer des [clés de cache personnalisées](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules), y compris une clé qui sert les pages mises en cache aux utilisateurs connectés. N'utilisez pas de règle qui met en cache les pages pour les utilisateurs connectés lorsque le SSO FastComments est activé.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) distribue les ressources statiques du site, telles que le CSS, le JavaScript, les images et les polices. Le script FastComments et les requêtes API du widget sont envoyés aux serveurs FastComments, et non au domaine du site, donc PressCDN ne les met pas en cache.