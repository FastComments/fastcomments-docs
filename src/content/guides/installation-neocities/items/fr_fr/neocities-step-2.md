Collez le code suivant dans le fichier à l'endroit où la section de commentaires doit apparaître, par exemple juste avant la balise de fermeture `</body>` :

[inline-code-attrs-start title = 'Code FastComments pour Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

Lorsque vous êtes connecté à FastComments, le snippet contient votre ID de tenant à la place de `demo`. S'il affiche toujours `tenantId: 'demo'`, connectez-vous et rechargez cette page, ou remplacez `demo` par votre ID de tenant.

La `<div>` est le conteneur dans lequel le widget est rendu. Pour placer la section de commentaires ailleurs sur la page, déplacez la `<div>` et conservez les deux balises `<script>` après elle.