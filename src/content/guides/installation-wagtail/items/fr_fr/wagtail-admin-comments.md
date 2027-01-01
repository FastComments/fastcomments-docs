Wagtail inclut une fonctionnalité de commentaires dans l'éditeur de page. Les éditeurs l'utilisent pour laisser des notes sur les champs d'une page et se répondre entre eux dans l'admin. Ces commentaires ne sont pas visibles pour les visiteurs du site et ne sont pas liés à FastComments. Les deux peuvent être utilisés sur le même site.

Les commentaires d'admin sont activés par défaut. Ils sont contrôlés par un paramètre Django :

[inline-code-attrs-start title = 'Désactiver les commentaires d\'admin Wagtail'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

Ce paramètre n'a aucun effet sur le widget FastComments. Les commentaires FastComments sont modérés dans votre [compte FastComments](https://fastcomments.com/auth/my-account), et non dans l'admin Wagtail.