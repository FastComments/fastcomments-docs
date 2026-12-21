[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Αυτή η διαδρομή μεταφέρει σχόλια και σελίδες από ένα `urlId` ή domain σε άλλο, όπως ακριβώς το [Εργαλείο Μεταφοράς Domain](/guide-migrations.html#migrating-domains) στο dashboard. Μπορούν να σταλούν έως 100 μεταφορές ανά αίτημα. Εκτελούνται με τη σειρά που δίνονται, οπότε η μεταφορά από `a` σε `b` ακολουθούμενη από `b` σε `c` λειτουργεί σωστά.

Κάθε μεταφορά έχει ένα `type`:

- Το `urlId` μεταφέρει τη σελίδα της οποίας το `urlId` είναι ακριβώς το `from`. Το `post-1` δεν ταιριάζει με το `post-10`.
- Το `domain` αντικαθιστά το `from` μέσα σε κάθε `urlId` και `url`, και ενημερώνει το `domain` κάθε σχολίου. Και οι δύο τιμές πρέπει να είναι ένα domain, όπως `old.example.com`.

Τα σχόλια, η σελίδα, οι αντιδράσεις σελίδας, οι ψήφοι, οι ειδοποιήσεις και οι συνδρομές μεταφέρονται όλα. Αν υπάρχει ήδη μια σελίδα στο `to`, οι δύο σελίδες συγχωνεύονται.

Η μεταφορά εκτελείται ως εργασία δέσμης (batch job). Η απάντηση περιέχει ένα `batchJobId`. Ερωτήστε το [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) για να παρακολουθείτε την πρόοδό του. Μόλις ολοκληρωθεί η εργασία, έχει ένα αποτέλεσμα ανά μεταφορά, και ένα `undoId` που μπορείτε να περάσετε στο [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post) εντός 90 ημερών.

Το αίτημα επικυρώνεται πριν οτιδήποτε μπει στην ουρά. Αν οποιαδήποτε μεταφορά είναι άκυρη, ολόκληρο το αίτημα αποτυγχάνει με `422` και δεν εκτελείται τίποτα.

Η τοποθέτηση μιας μεταφοράς στην ούρα δεν κοστίζει τίποτα. Όταν η εργασία ολοκληρωθεί, κοστίζει `1` credit ανά `1000` μεταφερόμενα σχόλια, με ελάχιστο το `1`.

[inline-code-attrs-start title = 'Παράδειγμα cURL για Page Migrations'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"migrations": [
		{"from": "old-post-id", "to": "new-post-id", "type": "urlId"},
		{"from": "old.example.com", "to": "new.example.com", "type": "domain"}
	]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Αιτήματος Page Migrations'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** Εκτελούνται με τη σειρά που δίνονται. Το πολύ 100. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** Το πολύ 1000 χαρακτήρες. Τα κενά στην αρχή και το τέλος αφαιρούνται. **/
    from: string
    /** Πρέπει να διαφέρει από το "from". Το πολύ 1000 χαρακτήρες. **/
    to: string
    /** Το "urlId" ταιριάζει μόνο το ακριβές urlId. Το "domain" αντικαθιστά την τιμή μέσα σε κάθε urlId και url. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Απάντησης Page Migrations'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** Συμπεριλαμβάνεται σε αποτυχία. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** Συμπεριλαμβάνεται σε αποτυχία. Για invalid-migration, ονομάζει τον δείκτη της πρώτης άκυρης μεταφοράς. **/
    reason?: string
    /** Περάστε το στο GET /api/v1/batch-jobs/:id για πρόοδο και αποτέλεσμα. **/
    batchJobId?: string
}
[inline-code-end]

#### Σημειώσεις

- Οι εργασίες για έναν tenant εκτελούνται μία τη φορά, οι παλαιότερες πρώτες. Μια δεύτερη μεταφορά περιμένει να ολοκληρωθεί η πρώτη.
- Το `PATCH /api/v1/pages/:id` με ένα νέο `urlId` αλλάζει μόνο τη σελίδα, όχι τα σχόλιά της. Χρησιμοποιήστε αυτή τη διαδρομή για να μεταφέρετε τα σχόλια μιας σελίδας.