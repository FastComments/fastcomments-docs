Η προσωρινή μνήμη σελίδων (page cache) του WordPress VIP αποθηκεύει απαντήσεις `200` για 30 λεπτά από προεπιλογή ([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)). Το widget του FastComments αποδίδεται στον browser του επισκέπτη: η cached HTML περιέχει ένα στοιχείο `<div id="fastcomments-widget">` και ένα script που φορτώνεται από το `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` για λογαριασμούς ΕΕ). Για επισκέπτες που δεν είναι συνδεδεμένοι στο WordPress, η διαμόρφωση του widget στη σελίδα προσδιορίζει μόνο την ανάρτηση, οπότε η ίδια cached σελίδα μπορεί να σερβίρεται σε όλους. Τα νέα σχόλια εμφανίζονται χωρίς να χρειάζεται εκκαθάριση της cache.

#### Συνδεδεμένοι Χρήστες και SSO

Όταν η επιλογή SSO του plugin είναι ενεργοποιημένη, κάθε σελίδα περιλαμβάνει ένα SSO payload για τον συνδεδεμένο χρήστη του WordPress. Τα αιτήματα συνδεδεμένων χρηστών του WordPress παρακάμπτουν τη cache σελίδων, οπότε μια σελίδα που περιέχει το SSO payload ενός χρήστη δεν σερβίρεται σε άλλον επισκέπτη.

Ο ίδιος κανόνας ισχύει για τη σελίδα ρύθμισης του plugin και τα αιτήματά του στο REST API, τα οποία αποστέλλονται με το cookie σύνδεσης του διαχειριστή.

#### Εκκαθάριση της Cache μετά τη Ρύθμιση

Σελίδες που έχουν αποθηκευτεί στην cache πριν ολοκληρωθεί η ρύθμιση του FastComments περιέχουν την προηγούμενη ενότητα σχολίων του theme μέχρι να λήξει η καταχώρησή τους στην cache. Για άμεση ενημέρωση συγκεκριμένων σελίδων, χρησιμοποιήστε ένα από τα [εργαλεία εκκαθάρισης page cache](https://docs.wpvip.com/how-tos/flush-the-page-cache/):

- Γραμμή εργαλείων διαχειριστή WordPress: ανοίξτε την ανάρτηση ενώ είστε συνδεδεμένοι και κάντε κλικ στο `Purge Page Cache`.
- Διαχειριστής WordPress: μεταβείτε στο `VIP > Purge Cache`, επιλέξτε `Purge a specific URL` και εισαγάγετε την πλήρη διεύθυνση URL.
- Πίνακας ελέγχου VIP: επιλέξτε το περιβάλλον, μεταβείτε στο `Performance > Cache`, εισαγάγετε έως 4.000 URLs, ένα ανά γραμμή, και επιλέξτε `Purge`.
- VIP-CLI: περάστε τα URLs στο `cache purge-url`:

[inline-code-attrs-start title = 'Εκκαθάριση αναρτήσεων με VIP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

Στο `VIP > Purge Cache` υπάρχει επίσης επιλογή για εκκαθάριση της cache ολόκληρου του ιστότοπου. Το WordPress VIP προειδοποιεί ότι μια πλήρης εκκαθάριση μπορεί να προκαλέσει προσωρινή αστάθεια και προβλήματα απόδοσης. Οι cached σελίδες ενημερώνονται εντός 30 λεπτών χωρίς αυτήν.