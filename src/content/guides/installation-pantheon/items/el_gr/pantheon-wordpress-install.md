Στο Pantheon, κώδικας μπορεί να προστεθεί ή να αλλάξει μόνο στο περιβάλλον Dev (και στα περιβάλλοντα Multidev). Τα Test και Live λαμβάνουν κώδικα μέσω deploys και ο κώδικάς τους είναι μόνο για ανάγνωση. Η εγκατάσταση ενός plugin από τον πίνακα ελέγχου του WordPress λειτουργεί μόνο στο Dev σε λειτουργία σύνδεσης SFTP. Αν το WordPress ζητήσει διαπιστευτήρια FTP, το περιβάλλον ή η λειτουργία σύνδεσης είναι λάθος.

#### Εγκατάσταση στο Dev

1. Στο Pantheon Site Dashboard, ανοίξτε την καρτέλα `Dev`, επιλέξτε `Code` και ορίστε τη λειτουργία σύνδεσης σε `SFTP`.
2. Κάντε κλικ στο `Site Admin` για να ανοίξετε τον πίνακα ελέγχου του WordPress του Dev.
3. Μεταβείτε στο `Plugins > Add New`, αναζητήστε το `FastComments` και κάντε κλικ στο `Install Now`.
4. Επιστρέψτε στο Site Dashboard, ελέγξτε τις εκκρεμείς αλλαγές, εισάγετε ένα μήνυμα commit και κάντε κλικ στο `Commit`.

Το plugin είναι επίσης διαθέσιμο από το [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/). Ιστότοποι βασισμένοι στο upstream `wordpress-composer-managed` του Pantheon προσθέτουν plugins με το Composer, από τον καθρέφτη του WordPress.org που έχει ρυθμιστεί στο `composer.json` του ιστότοπου (WPackagist ή WP Packages).

#### Deploy σε Test και Live

1. Ανοίξτε την καρτέλα `Test`, επιλέξτε `Deploys` και κάντε κλικ στο `Deploy Code from Development to Test Environment`.
2. Ανοίξτε την καρτέλα `Live`, επιλέξτε `Deploys` και κάντε κλικ στο `Deploy Code from Test to Live Environment`.

Η ενεργοποίηση του plugin αποθηκεύεται στη βάση δεδομένων, και κάθε περιβάλλον έχει τη δική του βάση δεδομένων. Ενεργοποιήστε το plugin σε κάθε περιβάλλον όπου θέλετε το FastComments, από το `Plugins` στον πίνακα ελέγχου του WordPress του αντίστοιχου περιβάλλοντος.

Τα ίδια βήματα με το Terminus:

[inline-code-attrs-start title = 'Εγκατάσταση και Deploy με το Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Εκτέλεση της εγκατάστασης στο Live

Κάντε κλικ στο `FastComments` στην αριστερή πλοήγηση του WordPress του Live ιστότοπου και ακολουθήστε τα βήματα εγκατάστασης. Η βάση δεδομένων του Live περιέχει τα τρέχοντα σχόλια του ιστότοπου, οπότε εκτελέστε την εγκατάσταση εκεί για να τα ανεβάσετε στο FastComments. Η εγκατάσταση περιγράφεται στον [οδηγό WordPress](/guide-installation-wordpress.html).

#### Απαιτήσεις δικτύου

Όλα τα αιτήματα που κάνει το plugin είναι εξερχόμενα αιτήματα HTTPS από το Pantheon προς το `fastcomments.com`, ή προς το `eu.fastcomments.com` για λογαριασμούς ΕΕ. Τα REST routes του plugin κάτω από το `/wp-json/fastcomments/v1/api/` χρησιμοποιούνται από τις σελίδες διαχείρισης του plugin και απαιτούν διαχειριστή.