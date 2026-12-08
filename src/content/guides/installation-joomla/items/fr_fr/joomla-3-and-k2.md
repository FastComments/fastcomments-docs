Les sites qui utilisent encore Joomla 3.9 ou 3.10 utilisent un package séparé, FastComments for Joomla 3. Il offre les mêmes fonctionnalités, paramètres et identifiants de fil de discussion que le package pour Joomla 4.4 et versions ultérieures, et remplace également les commentaires propres de K2 sur les éléments K2.

Il nécessite Joomla 3.9 ou 3.10 et PHP 5.6 ou version ultérieure. K2 est optionnel.

## Installer le package Joomla 3

1. Téléchargez `pkg_fastcomments-joomla3-<version>.zip` depuis la [dernière version Joomla 3](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest).
2. Dans l'administration Joomla, allez dans `Extensions > Manage > Install` et téléversez le ZIP.
3. Suivez le lien dans le message de confirmation vers les paramètres de **Content - FastComments**, saisissez votre Tenant ID et enregistrez.

Le package installe le plugin **Content - FastComments**, un plugin **K2 - FastComments**, et les mêmes quatre modules. Les deux plugins sont activés à l'installation. Les nouvelles versions apparaissent sous `Extensions > Manage > Update`.

## Éléments K2

Avec K2 installé, FastComments s'affiche à la place des commentaires propres de K2 sur chaque élément K2, et les nombres de commentaires apparaissent dans les listes K2. Le plugin K2 utilise les paramètres de **Content - FastComments**, et suit les options **Comments** propres à K2 pour chaque catégorie et élément : un élément avec les commentaires désactivés n'obtient ni widget ni compteur. La synchronisation des pages et les e-mails d'auteur fonctionnent pour les éléments K2 comme pour les articles.

L'onglet **K2** de **Content - FastComments** définit l'identifiant de fil de discussion de chaque élément. **Item ID**, la valeur par défaut, nomme le fil d'après l'identifiant K2 brut de l'élément, tel que `9263`. Les plugins K2 Disqus et JComments utilisent le même identifiant. **k2-item-ID** le nomme plutôt `k2-item-9263`.

## Migrer les commentaires K2 depuis Disqus

Si vos éléments K2 utilisaient le plugin Disqus, conservez **K2 Thread Identifier** sur **Item ID**. Importez ensuite votre export Disqus sous [Import](https://fastcomments.com/auth/my-account/manage-data/import) dans votre compte FastComments et cochez **Use Disqus Identifiers instead of page URLs**. Chaque élément K2 affiche alors ses anciens commentaires Disqus.

## Mise à niveau vers Joomla 4.4 ou version ultérieure

Le package Joomla 3 continue de fonctionner après la mise à niveau du cœur du site vers Joomla 4.4, et Joomla propose alors le package pour Joomla 4.4 et versions ultérieures sous `System > Update > Extensions`. Vous pouvez également le [télécharger](https://github.com/FastComments/fastcomments-joomla/releases/latest) et l'installer par-dessus le package Joomla 3. Il conserve les paramètres des plugins, et les articles gardent leurs identifiants de fil de discussion et leurs commentaires.

<sup>Note !</sup> K2 ne fonctionne que sur Joomla 3, donc les éléments K2 ont besoin d'un nouvel emplacement, comme les articles Joomla, avant la mise à niveau. Pour conserver les commentaires d'un élément après son déplacement, définissez le **Thread Identifier** du nouvel article sur l'ancien identifiant de l'élément.

Le code source et les versions sont disponibles sur [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy).