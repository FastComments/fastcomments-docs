Un livre d'or est une page contenant un seul fil de commentaires que les visiteurs signent. Sur Neocities, il s'agit d'un fichier HTML séparé qui contient le widget FastComments.

1. Sur le [Tableau de bord](https://neocities.org/dashboard) Neocities, cliquez sur `New File`.
2. Saisissez `guestbook.html` et cliquez sur `Create`.
3. Survolez `guestbook.html` et cliquez sur `Edit`.
4. Remplacez le contenu du fichier par la page suivante.
5. Cliquez sur `Save`.

[inline-code-attrs-start title = 'Page Livre d\'or Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Guestbook</title>
</head>
<body>
    <h1>Guestbook</h1>
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: 'guestbook',
            defaultSortDirection: 'NF',
            showLiveRightAway: true
        });
    </script>
</body>
</html>
[inline-code-end]

La page est publiée à l'adresse `/guestbook` sur le site. Faites un lien vers elle depuis les autres pages, par exemple avec `<a href="/guestbook">Guestbook</a>`.

Le code définit trois options :

- `urlId: 'guestbook'` donne au fil un identifiant fixe. Les entrées restent attachées au livre d'or si le fichier est renommé ou déplacé.
- `defaultSortDirection: 'NF'` affiche les entrées les plus récentes en premier.
- `showLiveRightAway: true` ajoute les nouvelles entrées à la page dès que les visiteurs signent. Sans cette option, les nouvelles entrées sont retenues derrière un bouton tel que « Show 2 New Comments ». Voir [Afficher les commentaires en direct immédiatement](/guide-customizations-and-configuration.html#show-live-right-away).

Pour ajouter le livre d'or à une page existante, collez uniquement la `<div>` et les deux balises `<script>` dans cette page.

Les entrées sont gérées depuis la page [Modérer les commentaires](https://fastcomments.com/auth/my-account/moderate-comments) du tableau de bord FastComments. Pour retenir les nouvelles entrées jusqu'à leur approbation, voir [Fonctionnement des approbations](/guide-moderation.html#moderation-approvals).

La page [Livre d'or moderne](https://fastcomments.com/modern-guestbook) décrit ce qu'offre un livre d'or FastComments et présente le même code pour d'autres plateformes de sites web.