[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Αυτή η διαδρομή αναιρεί κάθε μετανάστευση από μία εργασία [`POST /api/v1/pages/migrations`](#pages-migrations-post). Λάβετε το `undoId` από την ολοκληρωμένη εργασία μετανάστευσης με [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id). Ένα `undoId` μπορεί να χρησιμοποιηθεί για 90 ημέρες, και μόνο μία φορά.

Η αναίρεση εκτελείται ως εργασία παρτίδας, όπως η μετανάστευση, και η απάντηση περιέχει το `batchJobId` της. Μόλις ολοκληρωθεί η εργασία, το `pageMigrationUndoResult` της αναφέρει:

- `restored`: εγγραφές που επαναφέρθηκαν στις τιμές τους πριν από τη μετανάστευση.
- `skipped`: εγγραφές που δεν πειράχθηκαν επειδή άλλαξαν μετά τη μετανάστευση, ή δεν υπάρχουν πλέον. Μια μεταγενέστερη επεξεργασία δεν αντικαθίσταται ποτέ.
- `notRestorable`: εγγραφές που διέγραψε η μετανάστευση κατά τη συγχώνευση δύο σελίδων, ή κατά την αφαίρεση διπλότυπων page reacts. Αυτές δεν μπορούν να επαναφερθούν.

Οι μεταναστεύσεις αναιρούνται από τις νεότερες προς τις παλαιότερες, οπότε μια αλυσίδα όπως `a` προς `b` και στη συνέχεια `b` προς `c` ξετυλίγεται πίσω στο `a`. Μια εργασία μετανάστευσης που απέτυχε μερικώς μπορεί ακόμη να αναιρεθεί, κάτι που αναιρεί τις αλλαγές που έκανε πριν την αποτυχία.

Η καταχώρηση μιας αναίρεσης δεν κοστίζει τίποτα. Όταν ολοκληρωθεί η εργασία, κοστίζει `1` credit ανά `1000` επαναφερόμενες εγγραφές, με ελάχιστο `1`.

[inline-code-attrs-start title = 'Παράδειγμα cURL Αναίρεσης Μεταναστεύσεων Σελίδων'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Αιτήματος Αναίρεσης Μεταναστεύσεων Σελίδων'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή Απάντησης Αναίρεσης Μεταναστεύσεων Σελίδων'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Συμπεριλαμβάνεται σε αποτυχία.
     * undo-not-found (404): καμία μετανάστευση δεν έχει αυτό το undoId, ή είναι παλαιότερη των 90 ημερών.
     * already-undone (409) και undo-in-progress (409): η μετανάστευση έχει ήδη αναιρεθεί, ή μια αναίρεσή της είναι σε ουρά ή εκτελείται.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Συμπεριλαμβάνεται σε αποτυχία. **/
    reason?: string
    /** Περάστε στο GET /api/v1/batch-jobs/:id για πρόοδο και αποτέλεσμα. **/
    batchJobId?: string
}
[inline-code-end]