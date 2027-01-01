Les applications Softr Classic disposent d'un mode application monopage (SPA) sous `Settings`, `Advanced`. Il est désactivé par défaut. Lorsqu'il est activé, l'application passe d'une page à l'autre sans recharger la page entière.

En mode SPA, le code dans l'en-tête et le pied de page au niveau de l'application ne s'exécute qu'une seule fois, lors du premier chargement de la page. Conservez le code FastComments dans le bloc Custom Code de chaque page, et ne le déplacez pas vers les paramètres de code personnalisé au niveau de l'application.

Le script FastComments supprime le widget lorsque son élément est retiré de la page, ainsi les extraits de code de ce guide n'ont pas besoin de code de nettoyage.