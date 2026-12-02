Το widget του FastComments φορτώνεται μόνο σε domains που είναι καταγεγραμμένα στη [σελίδα διαμόρφωσης domains](https://fastcomments.com/auth/my-account/configure-domains) του λογαριασμού σας. Προσθέστε κάθε domain στο οποίο ανοίγει ο ιστότοπος.

#### Domains Περιβαλλόντων

Ένας ιστότοπος WP Engine μπορεί να έχει περιβάλλοντα Production, Staging και Development. Κάθε περιβάλλον έχει ένα προεπιλεγμένο domain στη μορφή `environmentname.wpenginepowered.com` ([Manage Sites and Environments](https://wpengine.com/support/environments/)). Προσθέστε τα εξής στη σελίδα διαμόρφωσης domains:

- Τα custom domains του περιβάλλοντος production, όπως `example.com` και `www.example.com`.
- Το domain `environmentname.wpenginepowered.com` κάθε περιβάλλοντος staging ή development όπου είναι ενεργό το plugin.
- Το domain `environmentname.wpenginepowered.com` του production, αν ο ιστότοπος ανοίγει σε αυτό το domain πριν συνδεθεί ένα custom domain.

#### Αντιγραφή Περιβαλλόντων

Ένα αντίγραφο που δημιουργείται με `Push to` ή `Pull from` στο User Portal περιλαμβάνει τη βάση δεδομένων όταν επιλέγετε `Full`, ή `Custom` με επιλεγμένους πίνακες βάσης δεδομένων ([Copy an Environment](https://wpengine.com/support/copy-site/)). Η βάση δεδομένων περιέχει τις ρυθμίσεις του plugin FastComments, οπότε ένα περιβάλλον staging που αντιγράφεται από το production χρησιμοποιεί τον ίδιο λογαριασμό FastComments και φορτώνει τα ίδια νήματα σχολίων με το production, επειδή το plugin ταυτοποιεί κάθε νήμα μέσω του WordPress post ID. Τα σχόλια που δημοσιεύονται στο staging εμφανίζονται στον ιστότοπο production. Αφαιρέστε τα δοκιμαστικά σχόλια από τη σελίδα moderation του FastComments μετά τις δοκιμές.

Η αντιγραμμένη βάση δεδομένων περιέχει επίσης το token που συνδέει το plugin με το FastComments, οπότε το αντίγραφο εκτελεί τον δικό του συγχρονισμό σχολίων με τον ίδιο λογαριασμό. Απενεργοποιήστε το plugin στα περιβάλλοντα staging και development όταν δεν γίνονται δοκιμές. Η απενεργοποίησή του αφαιρεί το token από τη βάση δεδομένων του συγκεκριμένου περιβάλλοντος και σταματά τον συγχρονισμό εκεί. Δεν αλλάζει τον ιστότοπο production.

Οι ρυθμίσεις WP Engine, όπως οι εξαιρέσεις cache, δεν αντιγράφονται μεταξύ περιβαλλόντων. Ελέγξτε το διακόπτη `Alternate cron` σε κάθε περιβάλλον ξεχωριστά.