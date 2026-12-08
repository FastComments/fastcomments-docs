Με το SSO, ή single sign-on, οι χρήστες που είναι συνδεδεμένοι στον ιστότοπό σας Joomla σχολιάζουν με τον λογαριασμό Joomla τους. Δεν υπάρχουν ξεχωριστοί λογαριασμοί προς δημιουργία ούτε συγχρονισμός χρηστών προς εκτέλεση. Οι ρυθμίσεις βρίσκονται στην καρτέλα **Single Sign-On** του plugin.

<div class="screenshot white-bg">
    <div class="title">Ρυθμίσεις Single Sign-On</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Ρυθμίσεις Single Sign-On" />
</div>

## Λειτουργίες SSO

### None

Η προεπιλογή. Οι επισκέπτες σχολιάζουν ως επισκέπτες ή με λογαριασμό FastComments.

### Secure

Υπογράφει την ταυτότητα κάθε χρήστη με το API Secret σας χρησιμοποιώντας [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), ώστε το FastComments να μπορεί να την επαληθεύσει. Αυτή είναι η μόνη λειτουργία που εμποδίζει έναν επισκέπτη να δημοσιεύσει ως άλλος χρήστης, και είναι η προτεινόμενη λειτουργία αφού οριστεί το API Secret. Μέχρι να εισαχθεί ένα API Secret, η Secure λειτουργεί ως None, ώστε το widget να μην ζητά ποτέ από συνδεδεμένους χρήστες να συνδεθούν ξανά.

### Simple

Μεταβιβάζει το όνομα, το email και το avatar του χρήστη στο FastComments χωρίς υπογραφή. Δεν απαιτείται API Secret.

## Άλλες ρυθμίσεις

| Ρύθμιση | Περιγραφή |
|---|---|
| **Commenter Name** | Εμφάνιση του **Name** ή του **Username** του Joomla στα σχόλια. |
| **Gravatar Avatars** | Χρήση του Gravatar κάθε χρήστη ως avatar του. Το URL του Gravatar περιέχει ένα hash της διεύθυνσης email του χρήστη. |

Οι Super Users του Joomla μεταβιβάζονται στο FastComments ως διαχειριστές, ώστε να μπορούν να κάνουν διαμεσολάβηση από το widget σχολίων. Οι σύνδεσμοι σύνδεσης και αποσύνδεσης του widget οδηγούν στη σελίδα σύνδεσης και στην εργασία αποσύνδεσης του Joomla και επιστρέφουν τον χρήστη στο άρθρο.

<sup>(Προαιρετικό)</sup> Προσθέστε τους διαχειριστές σας στο [Users & Administrators](https://fastcomments.com/auth/my-account/users) και τους συντονιστές στο [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) για να ενεργοποιήσετε την παρακολούθηση στατιστικών για αυτούς.

## Αλλαγή των δεδομένων χρήστη

Πριν υπογραφούν τα δεδομένα χρήστη, το plugin εκπέμπει το συμβάν `onFastCommentsUserData`. Ένα plugin μπορεί να αλλάξει τα δεδομένα, για παράδειγμα για να προσθέσει ένα `displayLabel` ή να ορίσει `isModerator` για μια ομάδα χρηστών. Τα ορίσματα του συμβάντος είναι `subject` (ο χρήστης Joomla), `userData` και `mode` (`secure` ή `simple`). Το [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) περιέχει ένα παράδειγμα plugin.

Για το πώς λειτουργεί γενικά το SSO, δείτε την [ενότητα SSO](/guide-customizations-and-configuration.html#sso) της τεκμηρίωσης προσαρμογών.