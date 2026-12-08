Les paramètres du plugin se trouvent dans `System > Manage > Plugins > Content - FastComments`. Les modules utilisent le Tenant ID, la région et les paramètres SSO du plugin, c'est donc le seul endroit où ils doivent être saisis.

<div class="screenshot white-bg">
    <div class="title">Paramètres du plugin</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="Paramètres du plugin" />
</div>

## Onglet Plugin

| Paramètre | Description |
|---|---|
| **Tenant ID** | Votre Tenant ID FastComments, disponible dans [Settings > API/SSO](https://fastcomments.com/auth/my-account/api). Requis. |
| **API Secret** | Depuis la même page. Nécessaire pour le SSO sécurisé, la synchronisation des pages et les e-mails des auteurs. |
| **Data Region** | **United States** pour les comptes sur fastcomments.com, **European Union** pour les comptes sur eu.fastcomments.com. **Custom** affiche les champs CDN URL et Site URL pour un déploiement dédié. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments, ou Image Chat. Voir Commenting Styles. |
| **Comment Counts in Listings** | Affiche le nombre de commentaires de chaque article dans les vues de catégorie, blog, articles en vedette et archives. |

## Onglet Where to Show

| Paramètre | Description |
|---|---|
| **Who Sees Comments** | Le niveau d'accès de visualisation dont un visiteur a besoin pour voir les commentaires et les compteurs. Par défaut : Public. |
| **Categories** | Toutes les catégories, uniquement les catégories sélectionnées, ou toutes sauf les catégories sélectionnées. Les sous-catégories ne sont pas incluses automatiquement. |

Utilisez **Who Sees Comments** pour restreindre les commentaires à un groupe d'utilisateurs. Le paramètre **Access** du plugin lui-même, dans la colonne de droite, doit rester Public, car les webhooks FastComments accèdent au site en tant qu'invité.

Chaque article peut remplacer ces règles depuis son onglet FastComments dans l'éditeur d'article. Voir Per-Article Settings.

## Identifiants de fil de discussion

Le fil de commentaires de chaque article est identifié par `joomla-article-<id>`, en utilisant l'identifiant numérique de l'article, de sorte que le fil reste le même lorsque le titre, l'alias ou la catégorie de l'article change. L'URL de la page envoyée avec le fil est l'URL canonique de l'article, sans les paramètres de suivi tels que `utm_source`.

<sup>Note !</sup> Le widget de commentaires s'affiche uniquement sur la vue d'un article seul. Les vues de catégorie, blog, articles en vedette et archives affichent un compteur de commentaires lorsque **Comment Counts in Listings** est activé.