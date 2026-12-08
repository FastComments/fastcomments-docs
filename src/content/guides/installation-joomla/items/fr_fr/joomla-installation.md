L'extension FastComments pour Joomla ajoute des commentaires en temps réel, un chat en direct, un chat collaboratif et un chat d'images aux articles Joomla. Elle fonctionne avec Joomla 5 et Joomla 6.

L'extension est un paquet unique qui installe :

- **Content - FastComments**, un plugin qui ajoute le widget de commentaires aux articles et les compteurs de commentaires aux listes d'articles
- **FastComments - Widget**, un module qui place des commentaires, un chat en direct, un chat collaboratif ou un chat d'images sur n'importe quelle page
- les modules **FastComments - Recent Comments**, **Recent Discussions** et **Top Pages**
- une bibliothèque partagée utilisée par le plugin et les modules

<div class="screenshot white-bg">
    <div class="title">Commentaires sous un article Joomla</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Commentaires sous un article Joomla" />
</div>

## Installer le paquet

1. Téléchargez `pkg_fastcomments-<version>.zip` depuis la [dernière version](https://github.com/FastComments/fastcomments-joomla/releases/latest). Utilisez le ZIP du paquet, et non les archives « Source code », qui ne sont pas installables.
2. Dans l'administration Joomla, allez dans `System > Install > Extensions`.
3. Dans l'onglet `Upload Package File`, déposez le ZIP.

Le programme d'installation vérifie les versions de Joomla et de PHP, installe toutes les parties du paquet et active le plugin. Le message de confirmation contient un lien vers les paramètres du plugin.

## Mises à jour

Le paquet enregistre le serveur de mises à jour FastComments. Les nouvelles versions apparaissent sous `System > Update > Extensions` et s'installent comme toute autre mise à jour Joomla. Les paramètres sont conservés d'une mise à jour à l'autre.

<sup>Note !</sup> L'extension ne dépend que du cœur de Joomla. Il n'y a aucune autre extension ni bibliothèque à installer.