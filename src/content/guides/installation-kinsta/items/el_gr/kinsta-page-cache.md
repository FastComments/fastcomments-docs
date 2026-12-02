Το Kinsta αποθηκεύει ολόκληρες σελίδες στο επίπεδο του διακομιστή και, όταν είναι ενεργοποιημένο το Edge Caching, στο δίκτυο του Cloudflare. Το FastComments λειτουργεί με обе τις κρυφές μνήμες χωρίς εξαιρέσεις ή κανόνες cache.

#### Ανώνυμοι Επισκέπτες

Το plugin εξάγει ένα στοιχείο `<div id="fastcomments-widget">` και ένα script που φορτώνει από το `cdn.fastcomments.com` και καλεί το `FastCommentsUI`. Τα σχόλια φορτώνονται στον browser του επισκέπτη και δεν αποδίδονται μέσα στο HTML. Για επισκέπτες που δεν είναι συνδεδεμένοι στο WordPress, η διαμόρφωση του widget στη σελίδα προσδιορίζει μόνο την ανάρτηση, οπότε η ίδια αποθηκευμένη σελίδα μπορεί να σερβίρεται σε όλους. Τα νέα σχόλια εμφανίζονται χωρίς να χρειάζεται να καθαριστεί η cache.

#### Συνδεδεμένοι Χρήστες και SSO

Όταν το SSO είναι ενεργοποιημένο στο plugin, το HTML της σελίδας περιέχει το SSO payload του συνδεδεμένου χρήστη του WordPress. Το Kinsta δεν σερβίρει αποθηκευμένες σελίδες σε συνδεδεμένους χρήστες:

- Η cache του διακομιστή του Kinsta ανιχνεύει τα cookies σύνδεσης του WordPress και παρακάμπτει την cache για αυτά τα αιτήματα ([Kinsta: WordPress cookies and PHP sessions](https://kinsta.com/blog/wordpress-cookies-php-sessions/)).
- Το Edge Caching παρακάμπτει την cache όπου υπάρχει συνδεδεμένος χρήστης ([Kinsta Docs: Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)).

Το SSO payload ενός χρήστη δεν αποθηκεύεται ποτέ σε αποθηκευμένη σελίδα ούτε σερβίρεται σε άλλον επισκέπτη. Η ρύθμιση του SSO περιγράφεται στον [οδηγό WordPress](/guide-installation-wordpress.html).

#### Καθαρισμός της Cache

Καθαρίστε την cache μετά την εγκατάσταση, τη διαμόρφωση ή την αφαίρεση του plugin, ώστε οι αποθηκευμένες σελίδες να ενσωματώσουν την αλλαγή. Οι αποθηκευμένες σελίδες λήγουν μετά από 24 ώρες από προεπιλογή.

- Στο MyKinsta, μεταβείτε στο `Sites > sitename > Caching > Server Caching` και κάντε κλικ στο `Clear cache`. Αν το Edge Caching είναι ενεργοποιημένο, καθαρίστε το και στο `Caching > Edge Caching`, το οποίο καθαρίζει μόνο την cache του edge.
- Στον πίνακα ελέγχου του WordPress, κάντε κλικ στο `Clear Caches` στη γραμμή εργαλείων διαχείρισης ή χρησιμοποιήστε τη σελίδα `Kinsta Cache` στην αριστερή πλοήγηση. Και τα δύο παρέχονται από το MU plugin του Kinsta, το οποίο το Kinsta εγκαθιστά στους ιστότοπούς του.
- Με το WP-CLI μέσω SSH, εκτελέστε `wp kinsta cache purge --all`.

Οι προσαρμογές του widget που γίνονται στον πίνακα ελέγχου του FastComments δεν απαιτούν καθαρισμό της cache, επειδή το widget τις φορτώνει στον browser.