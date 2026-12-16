Le même code peut être collé tel quel dans chaque page qui doit afficher des commentaires. Chaque page obtient son propre fil de commentaires, identifié par l'adresse de la page.

Neocities sert un fichier HTML sans son extension `.html` et redirige `/about.html` vers `/about`. Une page a donc une seule adresse et un seul fil.

Neocities n'a pas de modèles de pages, le code doit donc être ajouté séparément à chaque fichier HTML. Un site construit avec un générateur de site statique et téléversé sur Neocities peut placer le code une seule fois dans le fichier de layout du générateur.

## Conserver un fil lorsqu'un fichier est renommé

Renommer ou déplacer un fichier change l'adresse de la page. La page affiche alors un nouveau fil vide, et les commentaires existants restent attachés à l'ancienne adresse.

Pour que les commentaires restent attachés à une page quel que soit son nom de fichier, définissez un `urlId` fixe :

[inline-code-attrs-start title = 'Code FastComments pour Neocities avec un urlId fixe'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

Utilisez un `urlId` différent sur chaque page. Les pages qui utilisent le même `urlId` affichent le même fil. Consultez [Comment les commentaires sont liés aux pages et aux articles](/guide-customizations-and-configuration.html#url-id) pour plus de détails.