Το WordPress VIP συνιστά την ενεργοποίηση των plugins μέσω κώδικα. Ένα plugin που δεν είναι ενεργοποιημένο μέσω κώδικα μπορεί να ενεργοποιηθεί στην οθόνη `Plugins` του διαχειριστικού WordPress.

#### Ενεργοποίηση μέσω Κώδικα

Προσθέστε την παρακάτω γραμμή στο `/client-mu-plugins/plugin-loader.php` και κάντε commit στο ίδιο branch με το plugin:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

Απαιτείται η διαδρομή προς το κύριο αρχείο. Το `wpcom_vip_load_plugin( 'fastcomments' )` αναζητά τα `fastcomments/fastcomments.php` ή `fastcomments/plugin.php`, και το plugin δεν διαθέτει κανένα από αυτά τα αρχεία.

Μετά την ανάπτυξη, η οθόνη `Plugins` εμφανίζει το FastComments ως ενεργοποιημένο μέσω κώδικα, χωρίς συνδέσμους `Activate` και `Deactivate`.

Τα activation hooks δεν εκτελούνται για plugins που ενεργοποιούνται μέσω κώδικα ([Ενεργοποίηση plugin μέσω κώδικα](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). Το plugin FastComments δεν εξαρτάται από το activation hook του. Δημιουργεί τους πίνακες της βάσης δεδομένων του και προγραμματίζει το συμβάν συγχρονισμού του στο πρώτο αίτημα WordPress μετά τη φόρτωσή του, οπότε δεν χρειάζεται να ενεργοποιηθεί πρώτα στην οθόνη `Plugins`.

#### Ενεργοποίηση στην Οθόνη Plugins

Χωρίς τη γραμμή στο `plugin-loader.php`, μεταβείτε στο `Plugins` στο διαχειριστικό WordPress κάθε περιβάλλοντος και κάντε κλικ στο `Activate` κάτω από το FastComments. Αυτή η ενεργοποίηση αποθηκεύεται στη βάση δεδομένων του περιβάλλοντος, οπότε ένας συγχρονισμός δεδομένων από άλλο περιβάλλον την αντικαθιστά.

#### Multisite

Ένα plugin που φορτώνεται με το `wpcom_vip_load_plugin()` είναι ενεργό σε κάθε ιστότοπο ενός δικτύου multisite. Κάθε ιστότοπος συνδέεται με το FastComments ξεχωριστά, και ένας ιστότοπος δεν επικοινωνεί με το FastComments μέχρι ένας διαχειριστής να ανοίξει τη ρύθμιση του FastComments σε αυτόν. Οι ιστότοποι που δεν είναι συνδεδεμένοι διατηρούν το σύστημα σχολίων του WordPress.

Για να φορτώσετε το plugin μόνο σε επιλεγμένους ιστότοπους, ελέγξτε το ID του ιστότοπου:

[inline-code-attrs-start title = 'Φόρτωση του Plugin σε Επιλεγμένους Ιστότοπους του Δικτύου'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]