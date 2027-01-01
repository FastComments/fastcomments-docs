Le widget peut afficher une erreur d'autorisation comme la suivante :

<div class="screenshot white-bg">
    <div class="title">Configuration de domaine manquante</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Configuration de domaine manquante" />
</div>

Cette erreur signifie que le domaine de la page ne figure pas dans la liste des domaines autorisés pour votre compte FastComments.

Ajoutez chaque domaine qui doit charger les commentaires sur la [page de configuration des domaines](https://fastcomments.com/auth/my-account/configure-domains) de votre compte :

- L'adresse publiée, qui est de la forme `your-app.lovable.app`. Les espaces de travail sur les plans Business et Enterprise peuvent utiliser des adresses de la forme `app-name.workspace-subdomain.lovable.app`.
- Votre domaine personnalisé, si l'application en possède un. Lovable propose des domaines personnalisés sur les plans payants. Lorsqu'un domaine personnalisé est défini comme domaine principal, l'adresse `lovable.app` et les autres domaines de l'application redirigent vers celui-ci.
- L'aperçu, si le widget doit également s'y charger. L'aperçu possède sa propre adresse. Ouvrez l'aperçu dans un nouvel onglet et copiez le nom d'hôte depuis la barre d'adresse du navigateur.

Ajoutez le nom d'hôte complet, y compris la partie avant `lovable.app`. N'ajoutez pas `lovable.app` seul, car les applications d'autres utilisateurs de Lovable sont publiées sur le même domaine.

Si vous modifiez le sous-domaine de l'URL dans les paramètres du projet Lovable, l'application publiée est déplacée vers une nouvelle adresse `lovable.app`. Ajoutez la nouvelle adresse à votre compte FastComments.