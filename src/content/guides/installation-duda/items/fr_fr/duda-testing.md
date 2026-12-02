Les directives de Duda concernant le code personnalisé recommandent de créer une sauvegarde du site avant d'ajouter du code personnalisé, et de tester le code d'abord sur une page de test séparée.

L'aperçu de Duda fonctionne en HTTPS. Le code de FastComments charge son script en HTTPS, il est donc compatible avec l'aperçu et l'éditeur.

Pour prévisualiser une page en dehors de l'iframe de l'éditeur, modifiez le lien de l'éditeur sous la forme suivante, où `xxxxx` est l'identifiant du site provenant de votre lien d'éditeur :

[inline-code-attrs-start title = 'URL d\'aperçu Duda'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://my.duda.co/site/xxxxx/page?preview=true
[inline-code-end]

Les fils de commentaires sont identifiés par l'URL de la page. Un fil créé à partir d'une URL d'aperçu est distinct du fil sur la page publiée, vérifiez donc le résultat final sur le site publié.

Le support de Duda ne prend pas en charge le dépannage du code personnalisé. Pour les problèmes liés au widget de commentaires, contactez le support FastComments.