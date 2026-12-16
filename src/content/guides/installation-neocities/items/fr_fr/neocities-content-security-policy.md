Neocities envoie un en-tête `Content-Security-Policy` avec chaque page. Cet en-tête limite les ressources externes qu'une page peut charger et contacter.

Jusqu'au 31 octobre 2026, la politique des comptes gratuits bloquait les scripts demandant des données à d'autres sites web et bloquait les formulaires soumettant vers d'autres sites web. Les widgets de commentaires dépendant de l'un ou l'autre de ces éléments ne fonctionnaient pas sur les comptes gratuits.

Depuis cette date, les comptes gratuits utilisent une politique assouplie :

[inline-code-attrs-start title = 'Content-Security-Policy de Neocities pour les comptes gratuits'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

Le code FastComments charge un script depuis `cdn.fastcomments.com` et affiche la section de commentaires dans une iframe servie depuis `fastcomments.com`. Cette politique autorise les deux. Aucun plan Supporter ni aucune modification du site n'est nécessaire.

Si la section de commentaires n'apparaît pas, ouvrez la console développeur du navigateur sur la page et vérifiez la présence de messages mentionnant `Content-Security-Policy`.