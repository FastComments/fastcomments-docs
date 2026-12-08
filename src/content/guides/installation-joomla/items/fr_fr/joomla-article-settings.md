Le plugin ajoute un onglet **FastComments** à l'éditeur d'articles dans l'administration et sur le front end.

<div class="screenshot white-bg">
    <div class="title">Onglet FastComments dans l'éditeur d'articles</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-article-tab.webp" alt="Onglet FastComments dans l'éditeur d'articles" />
</div>

| Paramètre | Description |
|---|---|
| **Comments** | **Use plugin settings** applique les règles de catégorie du plugin. **Show** et **Hide** les remplacent pour cet article. |
| **Thread Identifier** | Vide, utilise `joomla-article-<id>`. Définissez une valeur pour utiliser un autre fil de discussion. |

Un identifiant de fil personnalisé a deux usages :

- **Conserver un fil importé.** Si des commentaires ont été importés depuis un autre système sous un identifiant différent, comme l'ancienne URL de l'article, saisissez cet identifiant pour afficher les commentaires importés sur l'article.
- **Partager un fil entre plusieurs articles.** Les articles ayant le même identifiant affichent les mêmes commentaires. Lorsque l'un d'eux est supprimé, la synchronisation des pages laisse le fil partagé en place.