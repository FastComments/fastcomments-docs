Le moyen le plus simple d'ajouter FastComments à Framer est le composant de code FastComments. Il ne nécessite aucun code et se dimensionne automatiquement au fil de commentaires, donc il n'y a aucune hauteur fixe à gérer.

1. Ouvrez [FastComments sur le Framer Marketplace](https://www.framer.com/marketplace/components/fastcomments/) et ajoutez-le à votre projet.
2. Déposez le composant sur une page. Pour donner à chaque article de blog ou autre élément CMS son propre fil, déposez-le plutôt sur le modèle de page de collection CMS.
3. Avec le composant sélectionné, définissez **Tenant ID** dans le panneau de propriétés à droite. Vous pouvez trouver votre Tenant ID sur [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret).
4. [Ajoutez le domaine de votre site à votre compte FastComments](https://fastcomments.com/auth/my-account/configure-domains), y compris votre domaine `framer.website` ou `framer.app` si vous en utilisez un, puis publiez votre site.

<div class="screenshot white-bg">
    <div class="title">Propriétés du composant FastComments</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="Propriétés du composant FastComments" />
</div>

Le canvas Framer affiche un espace réservé pour le composant. Le widget en direct s'exécute dans l'aperçu et sur votre site publié.

Le code source du composant est disponible sur [GitHub](https://github.com/FastComments/fastcomments-framer) si vous préférez le coller manuellement dans un nouveau fichier de code.