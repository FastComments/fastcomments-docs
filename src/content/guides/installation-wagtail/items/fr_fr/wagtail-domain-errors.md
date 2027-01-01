Le widget peut afficher une erreur d'autorisation comme celle-ci :

<div class="screenshot white-bg">
    <div class="title">Configuration de domaine manquante</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Configuration de domaine manquante" />
</div>

Cette erreur signifie que le domaine de la page ne figure pas dans la liste des domaines autorisés pour votre compte FastComments.

Ajoutez le domaine depuis lequel votre site Wagtail est servi sur la [page de configuration des domaines](https://fastcomments.com/auth/my-account/configure-domains) de votre compte. Si le projet comporte plusieurs sites sous `Settings` → `Sites`, ou un domaine de staging séparé, ajoutez chaque domaine devant charger les commentaires.

Le widget fonctionne sur `localhost` sans avoir à l'ajouter comme domaine.