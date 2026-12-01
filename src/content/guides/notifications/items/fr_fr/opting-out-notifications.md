Les notifications peuvent être désactivées de plusieurs manières. Si votre compte est géré par FastComments.com et non via SSO, vous pouvez configurer vos
notifications via la [page des paramètres de notifications](https://fastcomments.com/auth/my-account/edit-notifications).

Ici, vous pouvez configurer les notifications de réponses aux commentaires et de mentions, la fréquence des notifications (chaque minute, chaque heure ou chaque jour), la fréquence des notifications d'abonnement (chaque minute, chaque heure ou chaque jour), ainsi que toute notification en général. Si vous êtes administrateur de site ou
modérateur, vous disposerez également d'un paramètre distinct **Admin Notification Frequency** qui contrôle la fréquence à laquelle vous recevez des e-mails concernant les nouveaux commentaires sur votre site (par défaut, chaque heure), ainsi que la possibilité de configurer la fréquence de l'e-mail de synthèse (Digest Email).

Si un abonnement à une page vous envoie beaucoup d'e-mails, nous vous enverrons au maximum un e-mail par semaine pour vous demander si vous souhaitez toujours cette fréquence. Le lien dans cet e-mail vous amène à la page des paramètres de notifications pour la modifier. Pour les utilisateurs gérés via SSO, le lien ouvre une page où ils peuvent modifier la fréquence de chacun de leurs abonnements à des pages, ou se désabonner d'une page, sans compte FastComments.com.

De plus, chaque e-mail contient un lien de désabonnement. Pour les notifications de réponses aux commentaires, l'e-mail contient un lien pour **se désabonner des notifications pour ce commentaire**.

Les notifications contiendront également un lien de désabonnement pour les désactiver, ainsi que les en-têtes d'e-mail appropriés.

Les liens de désabonnement dans les e-mails peuvent être supprimés sur demande pour un tenant donné. De plus, le lien peut être personnalisé par domaine sur la page [My Domains](https://fastcomments.com/auth/my-account/configure-domains) sous **Show Advanced Options**, ou avec `footerUnsubscribeURL` sur la structure [DomainConfig](/guide-api.html#domain-config-structure). Les utilisateurs SSO sont envoyés directement vers cette URL. Les autres utilisateurs, tels que les commentateurs invités, sont d'abord désabonnés par FastComments, puis redirigés vers celle-ci, afin que la confirmation puisse être affichée sur votre propre site.