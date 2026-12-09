Le widget envoie ses requêtes aux serveurs FastComments, de sorte que l'activité des commentaires n'apparaît pas dans les statistiques de trafic ni dans les journaux d'accès du site WP Engine. Elle est signalée dans votre compte FastComments.

#### Mesurer l'activité des commentaires

La [page Analytics](https://fastcomments.com/auth/my-account/analytics) rapporte les éléments suivants pour le compte :

- `Users Online` : le nombre de visiteurs consultant actuellement des pages contenant le widget. Cette valeur est en direct.
- `Top Pages` : les pages avec le plus de commentaires. `Sort by users online` trie la liste selon les visiteurs actuels à la place.
- `Page Loads` : le nombre de fois qu'une page contenant le widget a été ouverte, par jour.
- `Comments Left` : tous les commentaires publiés, par jour, y compris les commentaires non approuvés et le spam.
- `Votes Left` : les votes sur les commentaires, par jour.
- `Accounts Created` : les commentateurs ayant commenté sur le site pour la première fois, et les nouveaux utilisateurs SSO, par jour.

Les métriques quotidiennes sont retardées jusqu'à une minute. Voir [Site Analytics](/guide-analytics.html#analytics-site).

Comparer `Comments Left` à `Page Loads` donne la part des vues d'articles qui aboutissent à un commentaire.

L'e-mail de récapitulatif envoyé aux administrateurs et modérateurs inclut également le nombre de nouveaux commentaires, de commentaires approuvés, de commentaires indésirables et de nouveaux utilisateurs pour la période.

#### Afficher l'activité sur le site

Le plugin remplace le nombre de commentaires WordPress affiché à côté de chaque article dans les listes d'articles par un nombre provenant de FastComments. Les nombres sont chargés avec une requête par page après le chargement de la page, de sorte qu'une page d'archive en cache affiche des nombres à jour.

Trois widgets listent l'activité de l'ensemble du site. Chacun est disponible sous forme de shortcode et de widget sous `Appearance > Widgets` :

- `[fastcomments_recent_comments]` liste les commentaires les plus récents. Voir [Recent Comments Widget](/guide-installation-wordpress.html#wordpress-recent-comments-widget).
- `[fastcomments_recent_discussions]` liste les articles avec l'activité de commentaires la plus récente. Voir [Recent Discussions Widget](/guide-installation-wordpress.html#wordpress-recent-discussions-widget).
- `[fastcomments_top_pages]` liste les articles les plus commentés. Voir [Top Pages Widget](/guide-installation-wordpress.html#wordpress-top-pages-widget).

Ces widgets chargent leur contenu dans le navigateur, de sorte qu'ils affichent des données à jour sur les pages servies depuis le cache de pages WP Engine.

#### Ramener les commentateurs

FastComments notifie les commentateurs par e-mail lorsque quelqu'un répond à leur commentaire ou les mentionne. Les commentateurs peuvent également s'abonner à un article et recevoir les nouveaux commentaires immédiatement, dans un récapitulatif horaire ou dans un récapitulatif quotidien. Les commentateurs connectés voient les notifications sous l'icône de cloche dans le widget. Voir [Notifications](/guide-notifications.html).

Les e-mails de notification sont envoyés par FastComments et n'utilisent pas la configuration e-mail du site WordPress.

Les nouveaux commentaires, votes et réponses apparaissent en direct pour les visiteurs qui ont l'article ouvert, sans recharger la page.

#### Réduire les étapes pour commenter

Lorsque l'option SSO du plugin est activée, les visiteurs connectés à WordPress peuvent commenter avec leur compte WordPress et ne créent pas de compte séparé. Le SSO est activé sous `SSO Settings` sur la page du plugin FastComments. Voir [Membership-Only Sites (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites) et les notes sur les utilisateurs connectés dans la section Page Cache de ce guide.

#### Sondages

Avec `Enable Polls` activé dans les paramètres de personnalisation du widget, un bouton de sondage est ajouté à la barre d'outils des commentaires. Les résultats sont mis à jour en direct pour tous ceux qui consultent l'article. Voir la [documentation des sondages](/guide-polls.html).