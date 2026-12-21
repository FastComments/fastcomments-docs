[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Αυτή η διαδρομή παρέχει την αφαίρεση ενός μεμονωμένου χρήστη SSO μέσω του id του.

Σημειώστε ότι η επαναφόρτωση του widget σχολίων με ένα payload για αυτόν τον χρήστη θα απλώς δημιουργήσει ξανά τον χρήστη απρόσκοπτα.

Η διαγραφή των σχολίων του χρήστη είναι δυνατή μέσω της παραμέτρου query `deleteComments`. Σημειώστε ότι αν αυτή είναι true:

1. Όλα τα σχόλια του χρήστη θα διαγραφούν live.
2. Όλα τα __child__ (πλέον ορφανά) σχόλια θα διαγραφούν ή θα ανωνυμοποιηθούν βάσει της ρύθμισης σελίδας που σχετίζεται με κάθε σχόλιο. Για παράδειγμα, αν η λειτουργία διαγραφής thread είναι "anonymize", τότε οι απαντήσεις θα παραμείνουν και τα σχόλια του χρήστη θα ανωνυμοποιηθούν. Αυτό ισχύει μόνο όταν το `commentDeleteMode` είναι `Remove` (η προεπιλεγμένη τιμή).
3. Το `creditsCost` γίνεται `2`.

### Ανωνυμοποιημένα Σχόλια

Μπορείτε να διατηρήσετε τα σχόλια του χρήστη αλλά απλώς να τα ανωνυμοποιήσετε ορίζοντας `commentDeleteMode=1`.

Αν τα σχόλια του χρήστη ανωνυμοποιηθούν, τότε οι ακόλουθες τιμές ορίζονται σε null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

Τα `isDeleted` και `isDeletedUser` ορίζονται σε `true`.

Κατά την απόδοση, το widget σχολίων θα χρησιμοποιήσει το `DELETED_USER_PLACEHOLDER` (προεπιλογή: "[deleted]") για το όνομα του χρήστη και το `DELETED_CONTENT_PLACEHOLDER` για το σχόλιο. Αυτά μπορούν να προσαρμοστούν μέσω του Widget Customization UI.

### Παραδείγματα

[inline-code-attrs-start title = 'Παράδειγμα cURL Αφαίρεσης SSOUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Αιτήματος Αφαίρεσης SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Δομή Απάντησης Αφαίρεσης SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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