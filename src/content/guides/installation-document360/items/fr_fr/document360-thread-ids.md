Le code définit `urlId`, qui identifie le fil de commentaires, à partir du chemin de l'article. Par exemple, l'article à l'adresse `https://docs.example.com/docs/set-up-billing` a pour `urlId` `/docs/set-up-billing`. Les paramètres de requête, le fragment d'URL et le domaine ne font pas partie de la valeur.

- Modifier le slug d'un article change son chemin, et l'article affiche alors un nouveau fil vide. Une règle de redirection dans Document360 ne déplace pas les commentaires. Modifier uniquement le titre ne change pas le slug.
- Un article dans la langue par défaut peut être disponible avec et sans le code de langue dans son URL, comme `/docs/en/set-up-billing` et `/docs/set-up-billing`. Le code supprime le code de langue par défaut du chemin afin que les deux URLs affichent le même fil.
- Les traductions dans d'autres langues conservent leur code de langue dans le chemin, de sorte que chaque traduction a son propre fil.

Modifier `DEFAULT_LANGUAGE` après que des commentaires ont été laissés change le `urlId` de certains articles, qui affichent alors un fil différent.

Consultez la [documentation sur urlId](/guide-customizations-and-configuration.html#url-id) pour plus d'informations.