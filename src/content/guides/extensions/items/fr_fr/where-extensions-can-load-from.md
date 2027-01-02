Le widget de commentaires ne charge une extension que si son script provient d'un endroit autorisé par votre compte. Sinon, l'extension est ignorée et le
reste du widget se charge normalement.

Une extension se charge lorsque son `path` correspond à l'un des cas suivants :

- Sur un domaine configuré pour votre compte, sur la page <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a>.
- Un script que vous avez ajouté à vos scripts autorisés.
- Sur un domaine que vous avez ajouté à vos domaines autorisés, ou sur un sous-domaine de celui-ci.
- Sur `localhost`, pour le développement.

#### Autoriser les scripts et les domaines

Si vous hébergez vos extensions ailleurs que sur votre propre site, par exemple sur un CDN, ajoutez cet endroit sur la
page <a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a>. Cette page ne figure pas dans le
menu du tableau de bord. Vous pouvez également la trouver en tapant `extension` dans la zone de recherche en haut du tableau de bord. Vous devez être
administrateur du compte pour y accéder.

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='Page Extension Sources avec une liste de scripts autorisés et une liste de domaines autorisés, chacun avec un champ pour en ajouter un autre'; title='Extension Sources' app-screenshot-end]

Il existe deux listes :

- **Allowed Scripts** autorise un script via son adresse `https` complète, telle que `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`.
  La chaîne de requête est ignorée, vous pouvez donc toujours ajouter quelque chose comme `?v=2` au `path` pour contourner les caches.
- **Allowed Domains** autorise tous les scripts d'un domaine et de ses sous-domaines, tels que `static.example.com`.

Chaque liste peut contenir jusqu'à 100 entrées. Elles ne sont pas facturées comme des domaines, et le widget de commentaires ne peut pas être utilisé sur ces domaines
à moins qu'ils ne soient également configurés sous My Domains.

Les modifications peuvent prendre jusqu'à une minute pour prendre effet.

#### CDN publics

Les extensions peuvent lire et modifier tout ce qui se trouve dans le widget de commentaires, n'autorisez donc que des endroits de confiance.

Les CDN publics et hébergeurs de fichiers tels que `cdn.jsdelivr.net`, `unpkg.com` et `raw.githubusercontent.com` ne peuvent pas être ajoutés comme domaine, car n'importe qui
peut y publier un script. Ajoutez plutôt l'adresse de votre script à Allowed Scripts, et incluez-y une version si le CDN le prend en charge.

#### Utiliser l'API

Les deux listes font partie de l'objet `Tenant`, sous les noms `allowedExtensionScripts` et `allowedExtensionDomains`. Vous pouvez les définir
lors de la <a href="/guide-api.html#tenant-post">création</a> ou de la <a href="/guide-api.html#tenant-patch">mise à jour</a> d'un tenant.

#### Mon extension ne se charge pas

Vérifiez que :

- Le `path` commence par `https://`.
- Le domaine dans le `path` est configuré pour votre compte, ou que le script ou son domaine figure sur la page Extension Sources.
- Le `tenantId` dans la configuration du widget correspond au compte auquel vous l'avez ajouté.
- L'adresse dans Allowed Scripts a le même chemin que celui que vous utilisez, y compris les majuscules et minuscules.