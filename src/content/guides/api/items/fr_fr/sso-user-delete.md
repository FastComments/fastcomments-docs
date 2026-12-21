[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Cette route permet la suppression d'un utilisateur SSO unique par son identifiant.

Notez que le rechargement du widget de commentaires avec un payload pour cet utilisateur recréera simplement l'utilisateur de manière transparente.

La suppression des commentaires de l'utilisateur est possible via le paramètre de requête `deleteComments`. Notez que si celui-ci est vrai :

1. Tous les commentaires de l'utilisateur seront supprimés en direct.
2. Tous les commentaires __enfants__ (désormais orphelins) seront supprimés ou anonymisés en fonction de la configuration de la page associée à chaque commentaire. Par exemple, si le mode de suppression de fil est « anonymize », les réponses resteront et les commentaires de l'utilisateur seront anonymisés. Ceci ne s'applique que lorsque `commentDeleteMode` est `Remove` (la valeur par défaut).
3. Le `creditsCost` devient `2`.

### Commentaires anonymisés

Vous pouvez conserver les commentaires de l'utilisateur mais simplement les anonymiser en définissant `commentDeleteMode=1`.

Si les commentaires de l'utilisateur sont anonymisés, les valeurs suivantes sont définies sur null :

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` et `isDeletedUser` sont définis sur `true`.

Lors du rendu, le widget de commentaires utilisera `DELETED_USER_PLACEHOLDER` (par défaut : « [deleted] ») pour le nom de l'utilisateur et `DELETED_CONTENT_PLACEHOLDER` pour le commentaire. Ceux-ci peuvent être personnalisés via l'interface de personnalisation du widget.

### Exemples

[inline-code-attrs-start title = 'Exemple cURL de suppression d\'un SSOUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête de suppression d\'un SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum SSOUserCommentDeleteMode {
    Remove = 0, // default
    Anonymize = 1
}

interface SSOUsersDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** You can set this to true to also delete the user's comments. This will double the credit cost. **/
    deleteComments?: 'true' | 'false'
    /** You can set this as desired to determine how to handle the user's comments. **/
    commentDeleteMode?: SSOUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse de suppression d\'un SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'user-does-not-exist'
    /** Included on failure. **/
    reason?: string
    user?: SSOUser; // We return the removed user on success.
}
[inline-code-end]