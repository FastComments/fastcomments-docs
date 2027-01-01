Ce guide ajoute le widget de commentaires en direct FastComments aux articles d'un site construit avec Pelican.

Pelican génère des pages statiques et ne stocke pas les commentaires. Son thème par défaut, `notmyidea`, prend en charge Disqus nativement. Si votre site l'utilise, consultez [Supprimer les commentaires Disqus](#pelican-remove-disqus).

La méthode de ce guide utilise le paramètre `THEME_TEMPLATES_OVERRIDES` de Pelican pour étendre le modèle d'article du thème à partir d'un dossier de votre projet. Le thème installé n'est pas modifié, la modification est donc conservée lors des mises à jour du thème.

Ce guide nécessite un compte FastComments. [Vous pouvez créer un compte ici.](https://fastcomments.com/auth/tenant-signup?packageId=flex)