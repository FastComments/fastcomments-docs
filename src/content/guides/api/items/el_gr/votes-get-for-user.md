[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Επιτρέπει την ανάκτηση ψήφων που έχει αφήσει ένας χρήστης σε ένα συγκεκριμένο `urlId`. Δέχεται ένα `userId` που μπορεί να είναι οποιοσδήποτε χρήστης του FastComments.com ή `SSO User`.

Το κόστος βασίζεται στον αριθμό των ψήφων που επιστρέφονται, με κόστος `1 credit per 1000` ψήφους που επιστρέφονται, με ελάχιστο `1`.

Αυτό είναι χρήσιμο αν θέλετε να δείξετε αν ένας χρήστης έχει ψηφίσει σε ένα σχόλιο. Κατά την ανάκτηση σχολίων, απλώς καλέστε αυτό το API ταυτόχρονα για τον χρήστη με το ίδιο `urlId`.

Αν χρησιμοποιείτε ανώνυμη ψηφοφορία, τότε θα πρέπει να περάσετε `anonUserId` αντί αυτού.

[inline-code-attrs-start title = 'Παράδειγμα cURL για ψήφους χρήστη'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Παράδειγμα cURL για ψήφους ανώνυμου χρήστη'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

Σημειώστε ότι οι ανώνυμες ψήφοι θα εμφανίζονται στη λίστα `appliedAuthorizedVotes`. Θεωρούνται εξουσιοδοτημένες καθώς δημιουργήθηκαν μέσω του API με ένα κλειδί API.

[inline-code-attrs-start title = 'Δομή αιτήματος ψήφων χρήστη'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή απάντησης ψήφων χρήστη'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'invalid-user-id'
    /** Included on failure. **/
    reason?: string
    /** Authorized, verified votes, applied to their corresponding comments. **/
    appliedAuthorizedVotes: Vote[]
    /** Votes pending verification, not yet applied to their corresponding comments. **/
    pendingVotes: Vote[]
}
[inline-code-end]