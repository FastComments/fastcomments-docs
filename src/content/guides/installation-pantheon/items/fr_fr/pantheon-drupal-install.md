Le module FastComments est publié sur [drupal.org/project/fcom](https://www.drupal.org/project/fcom). Il prend en charge Drupal 10 et 11 et nécessite PHP 8.1 ou plus récent. Le paquet Composer est `drupal/fcom` et le nom machine du module est `fastcomments`. Il ne dépend que des modules du cœur `user` et `field`.

#### Ajouter le module avec Integrated Composer

Les sites Drupal sur l'upstream `drupal-composer-managed` de Pantheon utilisent Integrated Composer. Pantheon exécute `composer install` lorsque le code est poussé, en utilisant le `composer.lock` validé, de sorte que seuls `composer.json` et `composer.lock` sont validés. L'installation de modules depuis l'interface d'administration Drupal ne met pas à jour `composer.json`, et les modules ajoutés de cette manière sont supprimés lors du build suivant.

1. Dans le Tableau de bord du site Pantheon, ouvrez l'onglet `Dev`, sélectionnez `Code`, et définissez le mode de connexion sur `Git`.
2. Cliquez sur `Clone with Git` et exécutez la commande de clonage dans un terminal.
3. Dans le clone, ajoutez le module et poussez la modification :

[inline-code-attrs-start title = 'Ajouter le module FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

L'environnement Dev suit la branche `master`. Pantheon exécute Composer et déploie la modification sur Dev.

#### Activer et configurer sur Dev

Activez le module avec Terminus, ou depuis `Extend` (`/admin/modules`) sur le site Dev :

[inline-code-attrs-start title = 'Activer le module sur Dev'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Configurez le Tenant ID, l'API Secret et le mode SSO dans `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`), et ajoutez le champ `FastComments` aux types de contenu. Ces étapes, ainsi que les options de stockage de l'API Secret en dehors de la base de données, sont décrites dans le [guide Drupal](/guide-installation-drupal.html).

#### Déployer vers Test et Live

1. Ouvrez l'onglet `Test`, sélectionnez `Deploys`, et cliquez sur `Deploy Code from Development to Test Environment`.
2. Ouvrez l'onglet `Live`, sélectionnez `Deploys`, et cliquez sur `Deploy Code from Test to Live Environment`.

Un déploiement ne déplace que le code. Le statut du module et la configuration du module sont stockés dans la base de données de chaque environnement. Activez et configurez le module sur Test et Live, ou déployez la configuration avec votre flux de gestion de configuration :

[inline-code-attrs-start title = 'Activer le module sur Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

Le module n'utilise pas le cron de Drupal, le cron horaire de Pantheon ne l'affecte donc pas. Le widget charge les commentaires depuis FastComments dans le navigateur lorsqu'une page est consultée.

#### URL de webhook

La page de paramètres du module affiche une URL de webhook (`/fastcomments/webhook`) à configurer dans la [page des webhooks FastComments](https://fastcomments.com/auth/my-account/manage-data/webhooks) pour les e-mails de notification de commentaires. L'URL est construite à partir du domaine de l'environnement sur lequel la page de paramètres est ouverte. Ouvrez la page de paramètres sur Live avec le domaine personnalisé du site, afin que le webhook pointe vers Live et non vers un domaine `pantheonsite.io`.