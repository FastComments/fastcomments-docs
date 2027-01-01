WordPress VIP recommande d'activer les plugins dans le code. Un plugin qui n'est pas activé dans le code peut être activé depuis l'écran `Plugins` de l'administration WordPress.

#### Activer dans le code

Ajoutez la ligne suivante à `/client-mu-plugins/plugin-loader.php` et commitez-la sur la même branche que le plugin :

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

Le chemin vers le fichier principal est requis. `wpcom_vip_load_plugin( 'fastcomments' )` recherche `fastcomments/fastcomments.php` ou `fastcomments/plugin.php`, et le plugin ne possède aucun de ces fichiers.

Après le déploiement, l'écran `Plugins` affiche FastComments comme activé via le code, sans les liens `Activate` et `Deactivate`.

Les hooks d'activation ne s'exécutent pas pour les plugins activés dans le code ([Activer un plugin via le code](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). Le plugin FastComments ne dépend pas de son hook d'activation. Il crée ses tables de base de données et planifie son événement de synchronisation lors de la première requête WordPress après son chargement, il n'a donc pas besoin d'être activé au préalable depuis l'écran `Plugins`.

#### Activer depuis l'écran Plugins

Sans la ligne dans `plugin-loader.php`, allez dans `Plugins` dans l'administration WordPress de chaque environnement et cliquez sur `Activate` sous FastComments. Cette activation est stockée dans la base de données de l'environnement, donc une synchronisation de données depuis un autre environnement l'écrase.

#### Multisite

Un plugin chargé avec `wpcom_vip_load_plugin()` est actif sur tous les sites d'un réseau multisite. Chaque site est connecté à FastComments séparément, et un site ne contacte pas FastComments tant qu'un administrateur n'a pas ouvert la configuration FastComments sur celui-ci. Les sites non connectés conservent le système de commentaires WordPress.

Pour charger le plugin uniquement sur certains sites, vérifiez l'ID du site :

[inline-code-attrs-start title = 'Charger le plugin sur certains sites du réseau'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]