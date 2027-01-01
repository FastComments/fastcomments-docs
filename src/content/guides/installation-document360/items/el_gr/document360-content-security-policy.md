Το Document360 διαθέτει μια προαιρετική ρύθμιση Content Security Policy (CSP) που περιορίζει ποιους εξωτερικούς πόρους μπορεί να φορτώσει ο ιστότοπος της βάσης γνώσεων. Αν είναι ενεργοποιημένη, προσθέστε τα domains του FastComments στην πολιτική. Αν δεν είναι ενεργοποιημένη, δεν απαιτείται καμία αλλαγή.

1. Στο portal της βάσης γνώσεων, μεταβείτε στο `Settings` > `Knowledge base site` > `Security`.
2. Προσθέστε το `https://cdn.fastcomments.com` στο πεδίο `Script source`.
3. Προσθέστε το `https://fastcomments.com` στο πεδίο `Frame source`.
4. Κάντε κλικ στο `Save`.

Διαχωρίστε πολλαπλά domains σε ένα πεδίο με κόμματα.

Για λογαριασμούς FastComments στην περιοχή της ΕΕ, χρησιμοποιήστε αντ' αυτών τα `https://cdn-eu.fastcomments.com` και `https://eu.fastcomments.com`.

Αν το widget δεν εμφανίζεται, ανοίξτε την κονσόλα προγραμματιστή του browser σε μια σελίδα άρθρου και ελέγξτε για μηνύματα που αναφέρουν το `Content-Security-Policy`.