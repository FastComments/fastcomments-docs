Un modèle d'article unique (Single Post) créé dans le Theme Builder d'Elementor remplace le modèle du thème pour les articles auxquels il s'applique. La section des commentaires du thème ne fait pas partie d'un modèle Elementor, le modèle a donc besoin du widget Post Comments d'Elementor. Le Theme Builder et le widget Post Comments nécessitent Elementor Pro.

#### Ajouter le widget Post Comments

1. Dans l'administration WordPress, allez dans `Elementor > Theme Builder`.
2. Sélectionnez le modèle Single Post et cliquez sur `Edit`. Pour créer un modèle, cliquez sur le signe plus à côté de `Single Post`.
3. Faites glisser le widget `Post Comments` depuis le panneau de widgets vers la position où les commentaires doivent apparaître, par exemple sous le widget `Post Content`.
4. Dans l'onglet `Content` du widget, laissez `Skin` réglé sur `Theme Comments` et `Source` réglé sur `Current Post`.
5. Cliquez sur `Publish`. Pour un nouveau modèle, ajoutez une condition d'affichage qui sélectionne les articles auxquels il s'applique, puis cliquez sur `Save & Close`.

`Theme Comments` est le seul skin disponible pour ce widget. Il affiche le modèle de commentaires WordPress, que le plugin FastComments remplace par le widget FastComments. Avec `Source` réglé sur `Current Post`, chaque article affiche son propre fil de commentaires. Avec `Source` réglé sur `Custom`, chaque article utilisant le modèle affiche le fil de l'article unique que vous sélectionnez.

Ouvrez un article publié pour vérifier le résultat. N'ajoutez qu'un seul widget Post Comments à un modèle, car le plugin affiche un seul widget de commentaires par page.

#### Si le modèle n'est pas appliqué

Un modèle Single Post ne s'applique qu'aux articles qui utilisent `Default Template` dans leurs paramètres de page. Les articles réglés sur Canvas, Full Width ou un autre modèle ne l'utilisent pas, même s'ils correspondent aux conditions d'affichage ([Créer un modèle Single Post](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/)).