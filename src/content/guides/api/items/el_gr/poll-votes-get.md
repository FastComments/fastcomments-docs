[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Εμφανίζει τις επιμέρους ψήφους πίσω από τα αποτελέσματα μιας ψηφοφορίας, ξεκινώντας από τις παλαιότερες. Μία μονάδα πίστωσης ανά 100 ψήφους που επιστρέφονται.

Μια ψηφοφορία ανήκει σε ένα σχόλιο, οπότε οι ψήφοι διαβάζονται μία ψηφοφορία τη φορά και το `commentId` είναι υποχρεωτικό. Περιορίστε περαιτέρω
με το `voterId` για να δείτε πώς ψήφισε ένα συγκεκριμένο άτομο, ή με το `optionId` για να εμφανίσετε όλους όσους επέλεξαν μια συγκεκριμένη επιλογή.

Το πολύ 1000 ψήφοι επιστρέφονται ανά κλήση. Χρησιμοποιήστε το `skip` για να σελιδοποιήσετε περισσότερες.

Η ρύθμιση `privacy` της ψηφοφορίας γίνεται σεβαστή: οι ψήφοι μιας ανώνυμης ψηφοφορίας δεν μπορούν να διαβαστούν, και το αίτημα αποτυγχάνει
με `poll-anonymous`. Δείτε τη δομή `PollVote` για λεπτομέρειες.

[inline-code-attrs-start title = 'Παράδειγμα cURL για PollVotes Get'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Αιτήματος PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetQueryParams {
    tenantId: string
    API_KEY: string
    commentId: string
    voterId?: string
    optionId?: string
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Απάντησης PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-comment-id' | 'poll-not-found' | 'poll-anonymous'
    /** Included on failure. **/
    reason?: string
    pollVotes: PollVote[]
}
[inline-code-end]

### Μέτρηση Ψήφων Ανά Επιλογή

Δεν χρειάζεται να προσθέσετε αυτούς τους αριθμούς για να πάρετε τα αποτελέσματα - η ψηφοφορία φέρει τους δικούς της μετρητές. Διαβάστε την ψηφοφορία με
`GET /api/v1/polls/:commentId` αντ' αυτού, και χρησιμοποιήστε αυτό το API όταν χρειάζεται να μάθετε ποιος ψήφισε.

### Κάθε Ψηφοφορία Σε Μια Σελίδα

Δεν υπάρχει καταχώρηση ψήφων για ολόκληρη τη σελίδα. Για να κάνετε αναφορά σε μια ολόκληρη σελίδα, ανακτήστε τα σχόλιά της με
`GET /api/v1/comments`, το οποίο επιστρέφει την ψηφοφορία κάθε σχολίου και τους μετρητές του, και στη συνέχεια διαβάστε τις ψήφους για τις
ψηφοφορίες που σας ενδιαφέρουν.