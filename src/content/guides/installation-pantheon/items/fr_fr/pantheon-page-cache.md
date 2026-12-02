Le Global CDN de Pantheon met en cache des pages complètes. FastComments fonctionne avec celui-ci sans règles de cache ni exclusions, aussi bien sur WordPress que sur Drupal.

#### Visiteurs anonymes

Le plugin WordPress et le module Drupal génèrent un élément conteneur et un script qui se charge depuis `cdn.fastcomments.com` et appelle `FastCommentsUI`. Les commentaires sont chargés dans le navigateur du visiteur, et non rendus dans le HTML. La configuration du widget dans la page est la même pour tous les visiteurs anonymes d'une page, de sorte que les pages mises en cache sont correctes pour tous les visiteurs anonymes, et les nouveaux commentaires apparaissent sans avoir à vider le cache.

Le module Drupal ajoute également le contexte de cache `user` et le tag de cache `config:fastcomments.settings` à sa sortie, de sorte que le cache de rendu propre à Drupal fait varier le widget par utilisateur et l'invalide lorsque les paramètres du module sont enregistrés.

#### Utilisateurs connectés et SSO

Avec le SSO activé, le HTML de la page contient la charge utile SSO de l'utilisateur connecté. Le Global CDN ne met pas en cache les requêtes qui transportent un cookie de session. La liste des motifs de cookies invalidant le cache de Pantheon inclut ([Documentation Pantheon : Working with Cookies](https://docs.pantheon.io/cookies)) :

- `S+ESS[a-z0-9]+`, qui correspond aux cookies de session `SESS` et `SSESS` de Drupal.
- `wordpress[A-Za-z0-9_]*`, qui correspond au cookie `wordpress_logged_in_` de WordPress.

Les requêtes des utilisateurs connectés contournent le cache, de sorte qu'une charge utile SSO n'est jamais stockée dans une page mise en cache ni servie à un autre visiteur. La liste des cookies est définie par Pantheon pour l'ensemble de la plateforme et ne peut pas être modifiée par site.

#### Vider le cache

Videz le cache d'un environnement après avoir activé, configuré ou supprimé FastComments sur celui-ci :

- Dans le Tableau de bord du site, ouvrez l'environnement et cliquez sur `Clear Caches`. Cela vide les caches de l'environnement ainsi que le Global CDN.
- Avec Terminus :

[inline-code-attrs-start title = 'Vider le cache de l\'environnement Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

Lors d'un déploiement vers Live depuis le tableau de bord, l'option `Clear Caches` vide le cache dans le cadre du déploiement. Les personnalisations du widget effectuées dans le tableau de bord FastComments ne nécessitent pas de vider le cache, car le widget les charge dans le navigateur.