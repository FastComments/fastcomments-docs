Το widget του FastComments φορτώνεται μόνο σε domains που είναι καταγεγραμμένα στη [σελίδα διαμόρφωσης domains](https://fastcomments.com/auth/my-account/configure-domains) του λογαριασμού σας. Προσθέστε κάθε domain στο οποίο ανοίγει ο ιστότοπος, συμπεριλαμβανομένων των hostnames παραγωγής, staging και preview.

#### Preview URLs

Μια εφαρμογή χωρίς κύριο domain σερβίρεται σε subdomain `*.pressdns.com` σε λειτουργία preview, και όλη η caching είναι απενεργοποιημένη στα preview URLs ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Για να δοκιμάσετε το FastComments σε ένα preview URL, προσθέστε αυτό το hostname στη σελίδα διαμόρφωσης domains.

#### Staging Sites

Ένας staging ιστότοπος Pagely είναι μια ξεχωριστή εφαρμογή με δικό της κύριο domain, συνήθως ένα subdomain όπως `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Προσθέστε το staging domain στη σελίδα διαμόρφωσης domains.

Το [Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) αντιγράφει τόσο τα αρχεία όσο και τη βάση δεδομένων, οπότε ένας staging ιστότοπος που κλωνοποιήθηκε από την παραγωγή διατηρεί τις ρυθμίσεις του plugin FastComments και το token που συνδέει το plugin με τον λογαριασμό σας στο FastComments. Ο staging ιστότοπος φορτώνει τα ίδια νήματα σχολίων με την παραγωγή, επειδή το plugin αναγνωρίζει κάθε νήμα μέσω του WordPress post ID.

Από την έκδοση 3.20.0, το plugin ανιχνεύει ότι ο ιστότοπος λειτουργεί σε διαφορετική διεύθυνση από αυτή στην οποία ήταν συνδεδεμένος. Σταματά τον συγχρονισμό σχολίων και χρηστών σε αυτόν τον ιστότοπο και εμφανίζει μια ειδοποίηση στο WordPress admin με τρεις επιλογές:

- `This is a copy`: ο συγχρονισμός παραμένει απενεργοποιημένος και τα σχόλια είναι μόνο για ανάγνωση σε αυτόν τον ιστότοπο. Χρησιμοποιήστε το για staging ιστότοπο.
- `The site moved`: η σύνδεση μεταφέρεται σε αυτή τη διεύθυνση και ο συγχρονισμός συνεχίζεται εδώ. Ο ιστότοπος στην παλιά διεύθυνση σταματά τον συγχρονισμό.
- `This is a new site`: ο ιστότοπος αποσυνδέεται από το FastComments και η εγκατάσταση ξεκινά από την αρχή. Τα σχόλια στο WordPress διατηρούνται.

Μέχρι να επιλέξει ένας διαχειριστής, οι επισκέπτες του staging ιστότοπου μπορούν ακόμα να δημοσιεύουν σχόλια, και αυτά τα σχόλια εμφανίζονται στον ιστότοπο παραγωγής. Η εξαίρεση είναι ένας ιστότοπος όπου το WordPress αναφέρει τύπο περιβάλλοντος διαφορετικό από `production`. Εκεί τα σχόλια είναι μόνο για ανάγνωση μέχρι να γίνει μια επιλογή. Επιλέξτε `This is a copy` μετά από κάθε κλωνοποίηση σε νέα staging διεύθυνση.

Για να διατηρήσετε έναν ιστότοπο σε παύση ανεξάρτητα από τη διεύθυνσή του, προσθέστε `define('FASTCOMMENTS_SAFE_MODE', true);` στο `wp-config.php` του. Ο συγχρονισμός παραμένει απενεργοποιημένος και τα σχόλια είναι μόνο για ανάγνωση μέχρι να αφαιρεθεί η γραμμή.

#### Domain Aliases

Αν ο ιστότοπος ανταποκρίνεται σε επιπλέον domains που έχουν προστεθεί στο Atomic στην καρτέλα `Domains` της εφαρμογής ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), όπως `www.example.com`, προσθέστε και κάθε alias στη σελίδα διαμόρφωσης domains.