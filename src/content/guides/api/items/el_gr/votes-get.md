[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Οι ψήφοι πρέπει να ανακτώνται μέσω `urlId`.

Το κόστος βασίζεται στον αριθμό των ψήφων που επιστρέφονται, με κόστος `1 credit per 1000` ψήφους που επιστρέφονται, με ελάχιστο `1`.

### Τύποι Ψήφων

Υπάρχουν τρεις τύποι ψήφων:

- Πιστοποιημένες ψήφοι (Authenticated Votes), οι οποίες εφαρμόζονται στο αντίστοιχο σχόλιο. Μπορείτε να τις δημιουργήσετε μέσω αυτού του API.
- Πιστοποιημένες ψήφοι (Authenticated Votes), οι οποίες είναι **σε εκκρεμότητα** επαλήθευσης και επομένως δεν έχουν ακόμη εφαρμοστεί στο σχόλιο. Αυτές δημιουργούνται όταν ένας χρήστης χρησιμοποιεί τον μηχανισμό *login to vote* του FastComments.com.
- Ανώνυμες ψήφοι (Anonymous Votes), οι οποίες εφαρμόζονται στο αντίστοιχο σχόλιο. Αυτές δημιουργούνται μαζί με τα ανώνυμα σχόλια.

Αυτές επιστρέφονται σε ξεχωριστές λίστες στο API για τη μείωση της σύγχυσης.

[inline-code-attrs-start title = 'Παράδειγμα cURL για ψήφους'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή αιτήματος ψήφων'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή απάντησης ψήφων'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesResponse {
    status: 'success' | 'failed'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Συμπεριλαμβάνεται σε περίπτωση αποτυχίας. **/
    reason?: string
    /** Εξουσιοδοτημένες, επαληθευμένες ψήφοι, εφαρμοσμένες στα αντίστοιχα σχόλιά τους. **/
    appliedAuthorizedVotes: Vote[]
    /** Ανώνυμες ψήφοι, εφαρμοσμένες στα αντίστοιχα σχόλιά τους. **/
    appliedAnonymousVotes: Vote[]
    /** Ψήφοι σε εκκρεμότητα επαλήθευσης, που δεν έχουν ακόμη εφαρμοστεί στα αντίστοιχα σχόλιά τους. **/
    pendingVotes: Vote[]
}
[inline-code-end]

#### Σημειώσεις για τις ανώνυμες ψήφους

Σημειώστε ότι οι ανώνυμες ψήφοι που δημιουργούνται μέσω αυτού του API θα εμφανίζονται στη λίστα `appliedAuthorizedVotes`. Θεωρούνται εξουσιοδοτημένες αφού δημιουργήθηκαν μέσω του API με κλειδί API.

Η δομή `appliedAnonymousVotes` προορίζεται για ψήφους που δημιουργήθηκαν χωρίς email, κλειδί API κ.λπ.