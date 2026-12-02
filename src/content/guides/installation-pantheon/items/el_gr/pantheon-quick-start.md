Ο κώδικας προστίθεται στο περιβάλλον Dev και αναπτύσσεται στα Test και Live. Κάθε περιβάλλον έχει τη δική του βάση δεδομένων, επομένως το plugin ή το module ενεργοποιείται και ρυθμίζεται σε κάθε περιβάλλον.

#### WordPress

1. Ορίστε το περιβάλλον Dev σε λειτουργία σύνδεσης SFTP, εγκαταστήστε το plugin FastComments από το `Plugins > Add New` στον πίνακα ελέγχου WordPress του ιστότοπου Dev και κάντε commit την αλλαγή στο Pantheon Site Dashboard.
2. Αναπτύξτε τον κώδικα στα Test και Live και ενεργοποιήστε το plugin στο Live.
3. Εκτελέστε τη ρύθμιση του FastComments στο Live.
4. Προαιρετικά, επιλέξτε `Every hour` ως `Sync Interval` στις `Advanced Settings` του plugin. Το Pantheon Cron εκτελεί το WP-Cron μία φορά την ώρα.

#### Drupal

1. Σε ένα τοπικό clone του repository του ιστότοπου, εκτελέστε `composer require drupal/fcom`, κάντε commit τα `composer.json` και `composer.lock` και κάντε push στο Dev.
2. Ενεργοποιήστε το module με `terminus drush <site>.dev -- en fastcomments -y` και ρυθμίστε το στο `/admin/config/content/fastcomments`.
3. Αναπτύξτε τον κώδικα στα Test και Live και, στη συνέχεια, ενεργοποιήστε και ρυθμίστε το module σε κάθε περιβάλλον.

#### Και στα δύο

Προσθέστε το custom domain του ιστότοπου και τα domains `pantheonsite.io` που χρησιμοποιείτε στη [σελίδα ρύθμισης domains](https://fastcomments.com/auth/my-account/configure-domains). Δεν χρειάζεται να αλλάξουν ρυθμίσεις του Global CDN.