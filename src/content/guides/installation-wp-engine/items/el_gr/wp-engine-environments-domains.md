Το widget του FastComments φορτώνεται μόνο σε domains που είναι καταγεγραμμένα στη [σελίδα διαμόρφωσης domains](https://fastcomments.com/auth/my-account/configure-domains) του λογαριασμού σας. Προσθέστε κάθε domain στο οποίο ανοίγει ο ιστότοπος.

#### Domains περιβαλλόντων

Ένας ιστότοπος WP Engine μπορεί να έχει περιβάλλοντα Production, Staging και Development. Κάθε περιβάλλον έχει ένα προεπιλεγμένο domain στη μορφή `environmentname.wpenginepowered.com` ([Manage Sites and Environments](https://wpengine.com/support/environments/)). Προσθέστε τα εξής στη σελίδα διαμόρφωσης domains:

- Τα custom domains του περιβάλλοντος production, όπως `example.com` και `www.example.com`.
- Το domain `environmentname.wpenginepowered.com` κάθε περιβάλλοντος staging ή development όπου είναι ενεργό το plugin.
- Το domain `environmentname.wpenginepowered.com` του production, αν ο ιστότοπος ανοίγει σε αυτό το domain πριν οριστεί ένα custom domain.

#### Αντιγραφή περιβαλλόντων

Ένα αντίγραφο που γίνεται με `Push to` ή `Pull from` στο User Portal περιλαμβάνει τη βάση δεδομένων όταν επιλέξετε `Full`, ή `Custom` με επιλεγμένους πίνακες βάσης δεδομένων ([Copy an Environment](https://wpengine.com/support/copy-site/)). Η βάση δεδομένων περιέχει τις ρυθμίσεις του plugin FastComments και το token που συνδέει το plugin με τον λογαριασμό σας στο FastComments. Ένα περιβάλλον staging που αντιγράφεται από το production φορτώνει τα ίδια νήματα σχολίων με το production, επειδή το plugin αναγνωρίζει κάθε νήμα μέσω του WordPress post ID.

Από την έκδοση 3.20.0, το plugin ανιχνεύει ότι ο ιστότοπος εκτελείται σε διαφορετική διεύθυνση από αυτή στην οποία συνδέθηκε. Σταματά τον συγχρονισμό σχολίων και χρηστών σε αυτό το περιβάλλον και εμφανίζει μια ειδοποίηση στο WordPress admin με τρεις επιλογές:

- `This is a copy`: ο συγχρονισμός παραμένει απενεργοποιημένος και τα σχόλια είναι μόνο για ανάγνωση σε αυτό το περιβάλλον. Χρησιμοποιήστε το για περιβάλλοντα staging και development.
- `The site moved`: η σύνδεση μεταφέρεται σε αυτή τη διεύθυνση και ο συγχρονισμός συνεχίζεται εδώ. Ο ιστότοπος στην παλιά διεύθυνση σταματά τον συγχρονισμό.
- `This is a new site`: ο ιστότοπος αποσυνδέεται από το FastComments και η εγκατάσταση ξεκινά από την αρχή. Τα σχόλια στο WordPress διατηρούνται.

Μέχρι να επιλέξει ένας διαχειριστής, οι επισκέπτες του αντιγράφου μπορούν ακόμα να δημοσιεύουν σχόλια, και αυτά τα σχόλια εμφανίζονται στον ιστότοπο production. Η εξαίρεση είναι ένα περιβάλλον όπου το WordPress αναφέρει τύπο περιβάλλοντος διαφορετικό από `production`. Εκεί τα σχόλια είναι μόνο για ανάγνωση μέχρι να γίνει μια επιλογή. Επιλέξτε `This is a copy` μετά την πρώτη αντιγραφή του production σε ένα περιβάλλον.

Η αλλαγή της διεύθυνσης WordPress του περιβάλλοντος production από το domain `environmentname.wpenginepowered.com` σε ένα custom domain μετά τη σύνδεση του plugin αποτελεί επίσης αλλαγή διεύθυνσης. Τα σχόλια συνεχίζουν να λειτουργούν στο περιβάλλον production στο μεταξύ. Επιλέξτε `The site moved` για να συνεχιστεί ο συγχρονισμός.

Για να διατηρήσετε ένα περιβάλλον σε παύση ανεξάρτητα από τη διεύθυνσή του, προσθέστε `define('FASTCOMMENTS_SAFE_MODE', true);` στο `wp-config.php` του. Ο συγχρονισμός παραμένει απενεργοποιημένος και τα σχόλια είναι μόνο για ανάγνωση μέχρι να αφαιρεθεί η γραμμή.

Οι ρυθμίσεις WP Engine, όπως οι εξαιρέσεις cache, δεν αντιγράφονται μεταξύ περιβαλλόντων. Ελέγξτε τη ρύθμιση `Alternate cron` σε κάθε περιβάλλον ξεχωριστά.