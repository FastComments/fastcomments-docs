Le widget HTML d'Elementor accepte le HTML, le CSS et le JavaScript, et est inclus dans le plugin Elementor gratuit ([widget HTML](https://elementor.com/help/html-widget/)). Utilisez-le pour ajouter des commentaires à une page individuelle, telle qu'une page d'atterrissage, sans le plugin FastComments.

Par défaut, seuls les administrateurs peuvent utiliser le widget HTML. Cela peut être modifié dans le Role Manager d'Elementor.

1. Ouvrez la page dans l'éditeur Elementor.
2. Faites glisser le widget `HTML` depuis le panneau de widgets jusqu'à la position où les commentaires doivent apparaître.
3. Collez le code suivant dans le champ `HTML Code` :

[code-example-start config = {}; title = 'Code FastComments pour Elementor'; code-example-end]

Publiez la page, ou mettez-la à jour si elle est déjà publiée.

Si vous êtes connecté à FastComments, le snippet ci-dessus contient votre ID de tenant. Si l'ID de tenant dans le snippet est `demo`, connectez-vous et rechargez cette page, ou remplacez `demo` par [votre ID de tenant](https://fastcomments.com/auth/my-account/get-acct-code).

#### Fils de commentaires

Le snippet identifie le fil de commentaires par l'URL de la page, de sorte que le même code peut être collé dans plusieurs pages et chaque page possède son propre fil. Pour conserver le fil lorsque l'URL change, définissez un [URL ID](/guide-customizations-and-configuration.html#url-id) dans la configuration, avec une valeur différente sur chaque page.

#### Utiliser une seule méthode par page

Le widget HTML ne supprime pas la section de commentaires WordPress. Si la page affiche également la section de commentaires WordPress, désactivez `Allow Comments` dans les paramètres de la page.

N'ajoutez pas le snippet aux articles qui affichent des commentaires via le plugin FastComments. Le plugin identifie les fils par l'ID d'article WordPress et le snippet par l'URL de la page, de sorte que les deux afficheraient des fils différents. La synchronisation planifiée du plugin ne copie pas les commentaires publiés via le snippet dans la base de données WordPress.