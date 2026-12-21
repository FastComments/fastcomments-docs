[api-resource-header-start name = 'SSOUser'; route = 'PATCH /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Αυτή η διαδρομή παρέχει τη δυνατότητα ενημέρωσης ενός μεμονωμένου χρήστη SSO.

[inline-code-attrs-start title = 'Παράδειγμα cURL ενημέρωσης SSOUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/sso-users/my-user-id?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"username": "notfordperfect"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή αιτήματος ενημέρωσης SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUserPatchQueryParams {
    tenantId: string
    API_KEY: string
    /** Όταν αλλάζει το email ή το username, μπορείτε να ορίσετε αυτό σε true για να ενημερωθούν και τα σχόλια του χρήστη. Αυτό διπλασιάζει το κόστος σε credits. **/
    updateComments: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή απάντησης ενημέρωσης SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUserPatchResponse {
    status: 'success' | 'failed'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'empty-request' | 'invalid-input' | 'missing-id' | 'user-does-not-exist'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    reason?: string
    user?: SSOUser; // Επιστρέφουμε τον πλήρη ενημερωμένο χρήστη σε περίπτωση επιτυχίας.
}
[inline-code-end]