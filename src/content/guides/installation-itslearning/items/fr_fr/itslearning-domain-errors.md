Le widget peut afficher une erreur d'autorisation comme la suivante :

<div class="screenshot white-bg">
    <div class="title">Configuration de domaine manquante</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Configuration de domaine manquante" />
</div>

Cette erreur signifie que le domaine de la page ne figure pas dans la liste des domaines autorisés pour votre compte FastComments.

Un lancement LTI depuis itslearning charge le fil de commentaires sur une page servie par `fastcomments.com`, il n'est donc pas nécessaire d'ajouter le domaine itslearning pour les lancements LTI.

Si vous intégrez également le code du widget FastComments directement dans d'autres pages, ajoutez le domaine de ces pages sur la [page de configuration des domaines](https://fastcomments.com/auth/my-account/configure-domains) de votre compte.