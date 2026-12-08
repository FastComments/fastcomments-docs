L'onglet **Sync and Notifications** du plugin maintient FastComments à jour avec vos articles et informe les auteurs par e-mail des nouveaux commentaires. Les deux fonctionnalités nécessitent l'API Secret.

<div class="screenshot white-bg">
    <div class="title">Paramètres de synchronisation et de notifications</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Paramètres de synchronisation et de notifications" />
</div>

## Synchronisation des pages

Avec **Sync Pages** activé (par défaut), l'enregistrement d'un article met à jour son titre et son URL dans FastComments, de sorte que le tableau de bord de modération et les modules Recent Discussions et Top Pages affichent le titre actuel. La suppression d'un article, en le vidant de la corbeille, supprime ses commentaires dans FastComments. Un fil de discussion encore utilisé par un autre article via un Thread Identifier n'est pas supprimé.

## E-mails aux auteurs

Avec **Email Authors** activé, le plugin envoie un e-mail à l'auteur d'un article lorsqu'un nouveau commentaire sur cet article est approuvé. Il utilise les paramètres de messagerie de Joomla. Le plugin reçoit les commentaires via un webhook FastComments :

1. Dans votre compte FastComments, allez dans [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks).
2. Ajoutez un webhook pour les commentaires nouveaux et mis à jour avec cette URL, en remplaçant `example.com` par l'adresse de votre site :

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

Le plugin vérifie la signature HMAC de chaque requête avec votre API Secret et rejette les requêtes non signées avec un HTTP 403.

Chaque commentaire envoie au maximum un e-mail. Un commentaire en attente de modération envoie son e-mail lorsqu'il est approuvé, si cela se produit dans la journée suivant sa publication. Les spams et les commentaires de l'auteur de l'article n'envoient aucun e-mail.