[api-resource-header-start name = 'TenantUser'; route = 'DELETE /api/v1/tenant-users/:id'; creditsCost = 5; creditsVary = true; api-resource-header-end]

Diese Route ermöglicht das Entfernen eines `TenantUser` anhand der ID.

Das Löschen der Kommentare des Benutzers ist über den Query-Parameter `deleteComments` möglich. Beachten Sie, dass wenn dieser auf true gesetzt ist:

1. Alle Kommentare des Benutzers werden live gelöscht.
2. Alle __untergeordneten__ (nun verwaisten) Kommentare werden je nach Seitenkonfiguration des jeweiligen Kommentars gelöscht oder anonymisiert. Wenn der Thread-Löschmodus beispielsweise "anonymize" ist, bleiben die Antworten erhalten und die Kommentare des Benutzers werden anonymisiert. Dies gilt nur, wenn `commentDeleteMode` auf `Remove` steht (der Standardwert).
3. Die `creditsCost` wird zu `10`.

### Anonymisierte Kommentare

Sie können die Kommentare des Benutzers beibehalten und einfach anonymisieren, indem Sie `commentDeleteMode=1` setzen.

Wenn die Kommentare des Benutzers anonymisiert werden, werden die folgenden Werte auf null gesetzt:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` und `isDeletedUser` werden auf `true` gesetzt.

Beim Rendern verwendet das Kommentar-Widget `DELETED_USER_PLACEHOLDER` (Standard: "[deleted]") für den Namen des Benutzers und `DELETED_CONTENT_PLACEHOLDER` für den Kommentar. Diese können über die Widget-Anpassungs-UI angepasst werden.

### Beispiele

[inline-code-attrs-start title = 'TenantUser Entfernung cURL Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser Entfernung Anfragestruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum TenantUserCommentDeleteMode {
    Remove = 0, // Standard
    Anonymize = 1
}

interface TenantUserDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** You can set this to true to also delete the user's comments. This will double the credit cost. **/
    deleteComments?: 'true' | 'false'
    /** You can set this as desired to determine how to handle the user's comments. **/
    commentDeleteMode?: TenantUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser Entfernung Antwortstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserDeleteResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'not-found' | 'unauthorized'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]