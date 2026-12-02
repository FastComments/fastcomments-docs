Το module FastComments είναι δημοσιευμένο στο [drupal.org/project/fcom](https://www.drupal.org/project/fcom). Υποστηρίζει Drupal 10 και 11 και απαιτεί PHP 8.1 ή νεότερη. Το πακέτο Composer είναι `drupal/fcom` και το machine name του module είναι `fastcomments`. Εξαρτάται μόνο από τα core modules `user` και `field`.

#### Προσθήκη του Module με Integrated Composer

Οι ιστοσελίδες Drupal στο upstream `drupal-composer-managed` του Pantheon χρησιμοποιούν Integrated Composer. Το Pantheon εκτελεί `composer install` όταν γίνεται push κώδικα, χρησιμοποιώντας το δεσμευμένο `composer.lock`, οπότε μόνο τα `composer.json` και `composer.lock` δεσμεύονται. Η εγκατάσταση modules από τη διαχείριση του Drupal δεν ενημερώνει το `composer.json`, και τα modules που προστίθενται έτσι αφαιρούνται στο επόμενο build.

1. Στο Pantheon Site Dashboard, ανοίξτε την καρτέλα `Dev`, επιλέξτε `Code`, και ορίστε τη λειτουργία σύνδεσης σε `Git`.
2. Κάντε κλικ στο `Clone with Git` και εκτελέστε την εντολή clone σε ένα τερματικό.
3. Στο clone, προσθέστε το module και κάντε push την αλλαγή:

[inline-code-attrs-start title = 'Προσθήκη του Module FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

Το περιβάλλον Dev παρακολουθεί το branch `master`. Το Pantheon εκτελεί το Composer και αναπτύσσει την αλλαγή στο Dev.

#### Ενεργοποίηση και Διαμόρφωση στο Dev

Ενεργοποιήστε το module με το Terminus, ή από το `Extend` (`/admin/modules`) στον ιστότοπο Dev:

[inline-code-attrs-start title = 'Ενεργοποίηση του Module στο Dev'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Διαμορφώστε το Tenant ID, το API Secret, και τη λειτουργία SSO στο `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`), και προσθέστε το πεδίο `FastComments` στους τύπους περιεχομένου. Αυτά τα βήματα, καθώς και οι επιλογές για αποθήκευση του API Secret εκτός βάσης δεδομένων, περιγράφονται στον [οδηγό Drupal](/guide-installation-drupal.html).

#### Ανάπτυξη στο Test και το Live

1. Ανοίξτε την καρτέλα `Test`, επιλέξτε `Deploys`, και κάντε κλικ στο `Deploy Code from Development to Test Environment`.
2. Ανοίξτε την καρτέλα `Live`, επιλέξτε `Deploys`, και κάντε κλικ στο `Deploy Code from Test to Live Environment`.

Μια ανάπτυξη μετακινεί μόνο κώδικα. Η κατάσταση και η διαμόρφωση των modules αποθηκεύονται στη βάση δεδομένων κάθε περιβάλλοντος. Ενεργοποιήστε και διαμορφώστε το module στο Test και στο Live, ή αναπτύξτε τη διαμόρφωση με τη ροή εργασίας διαχείρισης διαμορφώσεων:

[inline-code-attrs-start title = 'Ενεργοποίηση του Module στο Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

Το module δεν χρησιμοποιεί το Drupal cron, οπότε το ωριαίο cron του Pantheon δεν το επηρεάζει. Το widget φορτώνει τα σχόλια από το FastComments στον browser όταν προβάλεται μια σελίδα.

#### Webhook URL

Η σελίδα ρυθμίσεων του module εμφανίζει ένα webhook URL (`/fastcomments/webhook`) για διαμόρφωση στη [σελίδα webhooks του FastComments](https://fastcomments.com/auth/my-account/manage-data/webhooks) για email ειδοποιήσεων σχολίων. Το URL δημιουργείται από το domain του περιβάλλοντος στο οποίο ανοίγει η σελίδα ρυθμίσεων. Ανοίξτε τη σελίδα ρυθμίσεων στο Live με το custom domain του ιστότοπου, ώστε το webhook να δείχνει στο Live και όχι σε ένα domain `pantheonsite.io`.