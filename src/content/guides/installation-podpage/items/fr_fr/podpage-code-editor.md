L'éditeur visuel de Podpage peut réécrire le HTML écrit à la main lorsqu'une page est enregistrée. Podpage décrit la vue source `<>` comme adaptée aux intégrations et aux petits extraits de code, et fournit un éditeur de code pour les pages où le HTML doit rester exactement tel qu'écrit.

Si le widget cesse d'apparaître après la modification de la page, l'éditeur visuel a peut-être modifié le code FastComments. Pour éviter cela, passez la page à l'éditeur de code :

1. Dans le tableau de bord Podpage, allez dans `Pages`, ouvrez la page personnalisée et cliquez sur `Edit Page`.
2. Cliquez sur `Switch to the code editor` en haut de l'éditeur. Podpage enregistre la page et la rouvre dans l'éditeur de code.
3. Vérifiez que le code FastComments est complet, et collez-le à nouveau si ce n'est pas le cas.
4. Cliquez sur `Save`.

Revenir à l'éditeur visuel peut l'amener à réécrire ou supprimer des parties du HTML de la page lors du premier enregistrement de la page.

#### Pages Canvas

Une page personnalisée dont le `Page Style` est défini sur `Canvas` n'a pas de colonne de contenu, donc le widget occupe toute la largeur de la page. Les pages Podpage chargent Bootstrap 4, donc le widget peut recevoir la largeur de contenu standard en plaçant le code FastComments à l'intérieur d'un élément avec la classe `container` :

[inline-code-attrs-start title = 'Conteneur pour une page Canvas'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- Collez le code FastComments ici -->
</div>
[inline-code-end]