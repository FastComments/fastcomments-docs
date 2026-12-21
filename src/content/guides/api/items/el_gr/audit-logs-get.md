[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Αυτό το API χρησιμοποιεί σελιδοποίηση, που παρέχεται από τις παραμέτρους `skip`, `limit`, `before` και `after`. Τα AuditLogs επιστρέφονται σε σελίδες των `1000` από προεπιλογή, με μέγιστο `limit` τα `10000`, ταξινομημένα κατά `when` και `id`. Οι σελίδες είναι μεγάλες επειδή αυτό το endpoint συνήθως χρησιμοποιείται για εξαγωγή ιστορικού και όχι για διαδραστική περιήγηση σε αυτό.

Κάθε `100` καταγραφές που επιστρέφονται κοστίζουν `1` credit.

Από προεπιλογή, θα λάβετε μια λίστα με **τα νεότερα στοιχεία πρώτα**. Έτσι, μπορείτε να ξεκινήσετε την polling με `skip=0` και να σελιδοποιείτε μέχρι να βρείτε την τελευταία εγγραφή που έχετε ήδη καταναλώσει.

Εναλλακτικά, μπορείτε να ταξινομήσετε με τα παλαιότερα πρώτα και να σελιδοποιείτε μέχρι να μην υπάρχουν άλλες εγγραφές.

Η ταξινόμηση γίνεται ορίζοντας το `order` σε `ASC` ή `DESC`. Η προεπιλογή είναι `DESC`.

Η αναζήτηση κατά ημερομηνία είναι δυνατή μέσω των `before` και `after` ως χρονικές σημάνσεις με χιλιοστά του δευτερολέπτου. Τα `before` και `after` ΔΕΝ είναι inclusive, και το καθένα μπορεί να χρησιμοποιηθεί και από μόνο του.

## Εύρεση του τι συνέβη σε ένα άτομο

Κάθε γεγονός καταγράφει ποιος το εκτέλεσε (`username`, `userId`, `ip`) και, ξεχωριστά, σε τι εκτελέστηκε. Το `targetLabel` είναι μια αναγνώσιμη από τον άνθρωπο ετικέτα για αυτό το αντικείμενο, για παράδειγμα `jsmith (jsmith@example.com)`, και το `targetId` είναι το id του. Χρησιμοποιήστε το `target` για αναζήτηση με substring χωρίς διάκριση πεζών/κεφαλαίων στην ετικέτα, όταν γνωρίζετε το όνομα ή το email ενός ατόμου αλλά όχι το id του.

Οι διαγραφές καταγράφουν την ετικέτα τη στιγμή του γεγονότος, οπότε ένας αφαιρεμένος χρήστης ή moderator μπορεί να ταυτοποιηθεί ακόμα και αφού η υποκείμενη εγγραφή έχει εξαφανιστεί.

## Διαχειριζόμενοι tenants

Αν ο tenant σας διαχειρίζεται άλλους tenants, ορίστε `includeManagedTenants=true` για να επιστραφούν γεγονότα από τον tenant σας και από κάθε tenant που διαχειρίζεται σε μία απάντηση. Το `tenantId` κάθε επιστρεφόμενης καταγραφής σας λέει από ποιον tenant προήλθε.

[inline-code-attrs-start title = 'Παράδειγμα cURL για AuditLog'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Αιτήματος AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** Έως 10000. Προεπιλογή 1000. **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** Μόνο γεγονότα που εκτέλεσε αυτό το username. **/
    username?: string
    /** Μόνο γεγονότα από αυτή τη διεύθυνση IP. **/
    ip?: string
    /** Μόνο γεγονότα αυτού του τύπου. **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** Μόνο γεγονότα για αυτόν τον πόρο, π.χ. User ή Moderator. **/
    resourceName?: string
    /** Μόνο γεγονότα των οποίων το επηρεασμένο αντικείμενο έχει αυτό το id. **/
    targetId?: string
    /** Αναζήτηση substring χωρίς διάκριση πεζών/κεφαλαίων στην ετικέτα του επηρεασμένου αντικειμένου. **/
    target?: string
    /** Επιστρέφει επίσης γεγονότα από tenants που διαχειρίζεται αυτός ο tenant. **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Απάντησης AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** Συμπεριλαμβάνεται σε αποτυχία. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** Συμπεριλαμβάνεται σε αποτυχία. **/
    reason?: string
    /** Οι καταγραφές! **/
    auditLogs: AuditLog[]
}
[inline-code-end]