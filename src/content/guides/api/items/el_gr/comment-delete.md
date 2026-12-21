[api-resource-header-start name = 'Comment'; route = 'DELETE /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Αυτό το API endpoint παρέχει τη δυνατότητα διαγραφής ενός σχολίου.

Σημειώσεις:

- Αυτό το API μπορεί να ενημερώσει το widget σχολίων "live" αν επιθυμείται (αυτό αυξάνει το `creditsCost` από `1` σε `2`).
- Αυτό το API θα διαγράψει όλα τα θυγατρικά σχόλια.
- Αν το σχόλιο-στόχος είναι κλειδωμένο (`isLocked: true`), το αίτημα απορρίπτεται με `code: 'locked'`. Ξεκλειδώστε πρώτα το σχόλιο και μετά διαγράψτε το.

[inline-code-attrs-start title = 'Παράδειγμα cURL για DELETE σχολίου'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json'
[inline-code-end]


[inline-code-attrs-start title = 'Δομή αιτήματος DELETE σχολίου'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentDeleteQueryParams {
    tenantId: string
    API_KEY: string
	/** Ο χρήστης που πραγματοποιεί την ενημέρωση. Αν επιθυμείται, μπορεί να χρησιμοποιηθεί για να ελεγχθεί ότι μπορεί να διαγράψει το σχόλιο.  **/
    contextUserId?: string
	/** Αν το σχόλιο πρέπει να διαγραφεί "live" για τους χρήστες που βλέπουν στιγμιότυπα του widget σχολίων με το ίδιο urlId. ΣΗΜΕΙΩΣΗ: Διπλασιάζει το κόστος σε credits από 1 σε 2. **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή απόκρισης DELETE σχολίου'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentDeleteResponse {
    status: 'success' | 'failed'
    /** Συμπεριλαμβάνεται σε αποτυχία. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'not-found' | 'locked'
    /** Συμπεριλαμβάνεται σε αποτυχία. **/
    reason?: string
}
[inline-code-end]