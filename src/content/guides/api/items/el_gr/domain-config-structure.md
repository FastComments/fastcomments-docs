Ένα αντικείμενο `DomainConfig` αντιπροσωπεύει τη διαμόρφωση ενός domain για έναν tenant.

Η δομή του αντικειμένου `DomainConfig` είναι η εξής:

[inline-code-attrs-start title = 'Δομή Domain Config'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** Ένα domain, όχι URL, όπως "fastcomments.com" ή "www.example.com". Μπορεί να συμπεριληφθεί subdomain αν επιθυμείται περιορισμός σε subdomain. Μέγιστο 1000 χαρακτήρες. **/
    domain: string
    /** Το From-Name που χρησιμοποιείται κατά την αποστολή email. **/
    emailFromName?: string
    /** Το From-Email που χρησιμοποιείται κατά την αποστολή email. Βεβαιωθείτε ότι έχει ρυθμιστεί το SPF ώστε να επιτρέπεται στο mail.fastcomments.com να στέλνει email ως το domain που χρησιμοποιείται σε αυτό το attribute. **/
    emailFromEmail?: string
    /** READONLY. Πότε δημιουργήθηκε το αντικείμενο. **/
    createdAt: string
    /** Το λογότυπο που σχετίζεται με αυτό το domain. Χρησιμοποιείται σε email. Χρησιμοποιήστε HTTPS. **/
    logoSrc?: string
    /** Ένα μικρότερο λογότυπο που σχετίζεται με αυτό το domain. Χρησιμοποιήστε HTTPS. **/
    logoSrc100px?: string
    /** Το URL διαγραφής συνδρομής που χρησιμοποιείται στο footer κάθε απεσταλμένου email. Πρέπει να είναι https, σε ένα από τα ρυθμισμένα domains σας ή σε subdomain ενός από αυτά. Υποστηρίζει τη μεταβλητή "[userId]". Οι χρήστες SSO συνδέονται απευθείας σε αυτό. Οι άλλοι χρήστες διαγράφουν τη συνδρομή τους πρώτα μέσω του FastComments και μετά ανακατευθύνονται σε αυτό. Δείτε "Για Προσαρμογή Email" παρακάτω. **/
    footerUnsubscribeURL?: string
    /** Τα headers που χρησιμοποιούνται σε κάθε απεσταλμένο email. Χρήσιμα για παράδειγμα για τον ορισμό headers σχετικών με τη διαγραφή συνδρομής ώστε να βελτιωθεί η παράδοση. Μια εγγραφή List-Unsubscribe υποστηρίζει τη μεταβλητή "[userId]" και χρησιμοποιείται μόνο για χρήστες SSO. **/
    emailHeaders?: Record<string, string>
    /** Απενεργοποίηση όλων των συνδέσμων διαγραφής συνδρομής. Δεν συνιστάται, μπορεί να βλάψει τα ποσοστά παράδοσης. **/
    disableUnsubscribeLinks?: boolean
    /** Διαμόρφωση DKIM. **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'Δομή DKIM Config'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** Το όνομα domain στο DKIM record σας. **/
    domainName: string
    /** Ο DKIM key selector που θα χρησιμοποιηθεί. **/
    keySelector: string
    /** Το δημόσιο κλειδί, σε μορφή PEM. Επιστρέφεται στις απαντήσεις GET. **/
    publicKey: string
    /** @deprecated Δεν επιστρέφεται πλέον στις απαντήσεις του API. Γίνεται αποδεκτό κατά την εγγραφή για συμβατότητα με παλαιότερες εκδόσεις. **/
    privateKey?: string
}
[inline-code-end]

### Για Πιστοποίηση

Η Διαμόρφωση Domain χρησιμοποιείται για τον προσδιορισμό των ιστοσελίδων που μπορούν να φιλοξενούν το widget του FastComments για τον λογαριασμό σας. Πρόκειται για μια βασική μορφή
πιστοποίησης, που σημαίνει ότι η προσθήκη ή αφαίρεση οποιωνδήποτε Διαμορφώσεων Domain μπορεί να επηρεάσει τη διαθεσιμότητα της εγκατάστασης FastComments
στην παραγωγή.

Μην αφαιρείτε ή ενημερώνετε την ιδιότητα `domain` ενός `Domain Config` για ένα domain που χρησιμοποιείται αυτή τη στιγμή, εκτός αν σκοπός είναι η απενεργοποίηση αυτού του domain.

Αυτό έχει την ίδια συμπεριφορά με την αφαίρεση ενός domain από το [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains).

Επίσης, σημειώστε ότι η αφαίρεση ενός domain από το UI των `My Domains` θα αφαιρέσει οποιαδήποτε αντίστοιχη διαμόρφωση για αυτό το domain που ενδεχομένως έχει προστεθεί μέσω αυτού του UI.

### Για Προσαρμογή Email

Ο σύνδεσμος διαγραφής συνδρομής στο footer του email, και η λειτουργία one-click-unsubscribe που προσφέρουν πολλά προγράμματα email, μπορούν να ρυθμιστούν μέσω αυτού του API ορίζοντας `footerUnsubscribeURL` και `emailHeaders`, αντίστοιχα.

Το `footerUnsubscribeURL` μπορεί επίσης να οριστεί χωρίς το API, στη σελίδα [My Domains](https://fastcomments.com/auth/my-account/configure-domains) κάτω από **Show Advanced Options**, στην ενότητα **Unsubscribe Page** για κάθε domain.

Το `footerUnsubscribeURL` πρέπει να είναι URL `https://` του οποίου το host είναι ένα από τα ρυθμισμένα domains σας ή subdomain ενός από αυτά. Για παράδειγμα, αν το `example.com` είναι ρυθμισμένο, τόσο το `https://example.com/unsubscribed` όσο και το `https://www.example.com/unsubscribed` επιτρέπονται. Άλλα URL απορρίπτονται με τον κωδικό σφάλματος `footer-unsubscribe-url-invalid`.

Η συμπεριφορά του `footerUnsubscribeURL` εξαρτάται από τον χρήστη που λαμβάνει το email:

- **Οι χρήστες SSO** συνδέονται απευθείας στο URL σας, με το `[userId]` αντικατεστημένο από το SSO user id τους. Η ιστοσελίδα σας είναι υπεύθυνη για τη διαγραφή της συνδρομής τους, για παράδειγμα ορίζοντας το `optedInNotifications` σε `false` στο `SSOUser` μέσω του API.
- **Όλοι οι άλλοι χρήστες**, όπως ανώνυμοι σχολιαστές, συνδέονται πρώτα στο FastComments, επειδή μόνο το FastComments μπορεί να επαληθεύσει το αίτημά τους. Το FastComments διαγράφει τη συνδρομή τους από όλα τα email ειδοποιήσεων σχολίων και στη συνέχεια τους ανακατευθύνει στο URL σας, ώστε να μπορείτε να εμφανίσετε την επιβεβαίωση στη δική σας ιστοσελίδα. Δεν απαιτείται σύνδεση. Αν ο σύνδεσμος έχει λήξει, το FastComments εμφανίζει τη δική του σελίδα σφάλματος αντί για ανακατεύθυνση.

Η διαγραφή συνδρομής με ένα κλικ από τα προγράμματα email συνεχίζει να λειτουργεί για κάθε χρήστη. Οι χρήστες που δεν είναι χρήστες SSO λαμβάνουν πάντα τα headers `List-Unsubscribe` και `List-Unsubscribe-Post` του FastComments, ακόμα κι αν το `emailHeaders` ορίζει δικά του, καθώς το endpoint σας δεν έχει τρόπο να επαληθεύσει τα αιτήματά τους. Τα προγράμματα email στέλνουν αιτήματα ενός κλικ στο παρασκήνιο, οπότε αυτά δεν ανακατευθύνονται ποτέ.

### Για DKIM

Αφού ορίσετε τα DKIM DNS records σας, απλώς ενημερώστε το DomainConfig με τη διαμόρφωση DKIM σας χρησιμοποιώντας την ορισμένη δομή.