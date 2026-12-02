Το Global CDN του Pantheon αποθηκεύει ολόκληρες σελίδες στην cache. Το FastComments λειτουργεί με αυτό χωρίς κανόνες ή εξαιρέσεις cache, τόσο σε WordPress όσο και σε Drupal.

#### Ανώνυμοι Επισκέπτες

Το πρόσθετο WordPress και η μονάδα Drupal εξάγουν ένα στοιχείο container και ένα script που φορτώνεται από το `cdn.fastcomments.com` και καλεί το `FastCommentsUI`. Τα σχόλια φορτώνονται στον browser του επισκέπτη και δεν αποδίδονται μέσα στο HTML. Η διαμόρφωση του widget στη σελίδα είναι ίδια για κάθε ανώνυμο επισκέπτη μιας σελίδας, οπότε οι σελίδες στην cache είναι σωστές για όλους τους ανώνυμους επισκέπτες και τα νέα σχόλια εμφανίζονται χωρίς να χρειάζεται να καθαριστεί η cache.

Η μονάδα Drupal προσθέτει επίσης το `user` cache context και το `config:fastcomments.settings` cache tag στην έξοδό της, ώστε η δική της render cache του Drupal να διαφοροποιεί το widget ανά χρήστη και να το ακυρώνει όταν αποθηκεύονται οι ρυθμίσεις της μονάδας.

#### Συνδεδεμένοι Χρήστες και SSO

Με ενεργοποιημένο το SSO, το HTML της σελίδας περιέχει το SSO payload του συνδεδεμένου χρήστη. Το Global CDN δεν αποθηκεύει στην cache αιτήματα που φέρουν session cookie. Η λίστα των μοτίβων cookies που παρακάμπτουν την cache του Pantheon περιλαμβάνει ([Τεκμηρίωση Pantheon: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`, που ταιριάζει με τα session cookies `SESS` και `SSESS` του Drupal.
- `wordpress[A-Za-z0-9_]*`, που ταιριάζει με το cookie `wordpress_logged_in_` του WordPress.

Τα αιτήματα από συνδεδεμένους χρήστες παρακάμπτουν την cache, οπότε ένα SSO payload δεν αποθηκεύεται ποτέ σε σελίδα της cache ούτε σερβίρεται σε άλλον επισκέπτη. Η λίστα cookies ορίζεται από το Pantheon για ολόκληρη την πλατφόρμα και δεν μπορεί να αλλάξει ανά ιστότοπο.

#### Καθαρισμός της Cache

Καθαρίστε την cache ενός περιβάλλοντος μετά την ενεργοποίηση, τη διαμόρφωση ή την αφαίρεση του FastComments σε αυτό:

- Στο Site Dashboard, ανοίξτε το περιβάλλον και κάντε κλικ στο `Clear Caches`. Αυτό καθαρίζει τις caches του περιβάλλοντος και το Global CDN.
- Με το Terminus:

[inline-code-attrs-start title = 'Καθαρισμός της Cache του Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

Κατά την ανάπτυξη στο Live από το dashboard, η επιλογή `Clear Caches` καθαρίζει την cache ως μέρος της ανάπτυξης. Οι προσαρμογές του widget που γίνονται στο dashboard του FastComments δεν απαιτούν καθαρισμό της cache, επειδή το widget τις φορτώνει στον browser.