Le thème `notmyidea` affiche une section de commentaires Disqus sur les articles lorsque `DISQUS_SITENAME` et `SITEURL` sont tous deux définis. Comme `SITEURL` est généralement vide pendant le développement, la section Disqus peut être absente de l'aperçu local et présente sur le site publié.

Pour afficher uniquement FastComments, supprimez la ligne `DISQUS_SITENAME` de `pelicanconf.py` et de `publishconf.py`, puis générez à nouveau le site. Cela supprime également le script de comptage de commentaires Disqus du thème ainsi que les liens de commentaires sur les listes d'articles.

Le thème `simple` n'inclut pas de section de commentaires.

Les autres thèmes peuvent avoir leurs propres paramètres de commentaires. Reportez-vous à la documentation du thème pour connaître leurs noms, et désactivez-les afin que les articles n'affichent pas deux sections de commentaires.