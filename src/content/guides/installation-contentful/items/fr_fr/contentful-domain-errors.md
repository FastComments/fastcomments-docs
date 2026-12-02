Le widget peut afficher une erreur d'autorisation comme la suivante :

<div class="screenshot white-bg">
    <div class="title">Configuration de domaine manquante</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Configuration de domaine manquante" />
</div>

Cette erreur signifie que le domaine de la page ne figure pas dans la liste des domaines autorisés pour votre compte FastComments.

Ajoutez le domaine du frontend qui affiche vos entrées Contentful sur la [page de configuration des domaines](https://fastcomments.com/auth/my-account/configure-domains) de votre compte. Les domaines propres à Contentful n'ont pas besoin d'être ajoutés, car le widget s'exécute sur les pages du frontend. Si le site est également servi depuis d'autres domaines, tels que des environnements de staging ou de prévisualisation, ajoutez également ces domaines.