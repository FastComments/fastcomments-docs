[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Diese Route ermöglicht das Entfernen eines einzelnen SSO-Benutzers anhand seiner ID.

Beachten Sie, dass beim erneuten Laden des Kommentar-Widgets mit einem Payload für diesen Benutzer der Benutzer nahtlos neu erstellt wird.

Das Löschen der Kommentare des Benutzers ist über den Query-Parameter `deleteComments` möglich. Beachten Sie, dass Folgendes gilt, wenn dieser auf true gesetzt ist:

1. Alle Kommentare des Benutzers werden live gelöscht.
2. Alle __untergeordneten__ (nun verwaisten) Kommentare werden je nach Seitenkonfiguration des jeweiligen Kommentars gelöscht oder anonymisiert. Wenn der Thread-Löschmodus beispielsweise "anonymize" ist, bleiben die Antworten erhalten und die Kommentare des Benutzers werden anonymisiert. Dies gilt nur, wenn `commentDeleteMode` auf `Remove` gesetzt ist (der Standardwert).
3. Die `creditsCost` wird zu `2`.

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

[inline-code-attrs-start title = 'cURL-Beispiel zum Entfernen eines SSOUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Anfragestruktur für das Entfernen eines SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum SSOUserCommentDeleteMode {
    Remove = 0, // Standard
    Anonymize = 1
}

interface SSOUsersDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** Sie können dies auf true setzen, um auch die Kommentare des Benutzers zu löschen. Dies verdoppelt die Credit-Kosten. **/
    deleteComments?: 'true' | 'false'
    /** Sie können dies nach Bedarf festlegen, um zu bestimmen, wie mit den Kommentaren des Benutzers umgegangen wird. **/
    commentDeleteMode?: SSOUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'Antwortstruktur für das Entfernen eines SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** Im Fehlerfall enthalten. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'user-does-not-exist'
    /** Im Fehlerfall enthalten. **/
    reason?: string
    user?: SSOUser; // Bei Erfolg geben wir den entfernten Benutzer zurück.
}
[inline-code-end]