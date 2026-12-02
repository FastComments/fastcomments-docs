Το widget του FastComments φορτώνεται μόνο σε domains που είναι καταγεγραμμένα στη [σελίδα διαμόρφωσης domains](https://fastcomments.com/auth/my-account/configure-domains) του λογαριασμού σας. Προσθέστε κάθε domain στο οποίο ανοίγει ο ιστότοπος, συμπεριλαμβανομένων των hostnames παραγωγής, staging και preview.

#### Preview URLs

Μια εφαρμογή χωρίς κύριο domain εξυπηρετείται σε υποτομέα `*.pressdns.com` σε λειτουργία preview, και όλη η προσωρινή αποθήκευση (caching) είναι απενεργοποιημένη στα preview URLs ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Για να δοκιμάσετε το FastComments σε ένα preview URL, προσθέστε αυτό το hostname στη σελίδα διαμόρφωσης domains.

#### Staging Sites

Ένας ιστότοπος staging της Pagely είναι μια ξεχωριστή εφαρμογή με το δικό της κύριο domain, συνήθως έναν υποτομέα όπως `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Προσθέστε το staging domain στη σελίδα διαμόρφωσης domains.

Το [Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) αντιγράφει τόσο τα αρχεία όσο και τη βάση δεδομένων, οπότε ένας ιστότοπος staging που έχει κλωνοποιηθεί από την παραγωγή διατηρεί τις ρυθμίσεις του plugin FastComments. Ο ιστότοπος staging χρησιμοποιεί τότε τον ίδιο λογαριασμό FastComments και φορτώνει τα ίδια νήματα σχολίων με την παραγωγή, επειδή το plugin αναγνωρίζει κάθε νήμα μέσω του WordPress post ID. Τα σχόλια που δημοσιεύονται στο staging εμφανίζονται στον ιστότοπο παραγωγής. Αφαιρέστε τα δοκιμαστικά σχόλια από τη σελίδα διαμεσολάβησης (moderation) του FastComments μετά τις δοκιμές.

Η αντιγραμμένη βάση δεδομένων περιέχει επίσης το token που συνδέει το plugin με το FastComments, οπότε ο ιστότοπος staging εκτελεί τον δικό του συγχρονισμό σχολίων με τον ίδιο λογαριασμό. Απενεργοποιήστε το plugin στο staging όταν δεν γίνονται δοκιμές. Η απενεργοποίησή του αφαιρεί το token από τη βάση δεδομένων του staging και σταματά τον συγχρονισμό εκεί. Δεν αλλάζει τον ιστότοπο παραγωγής.

#### Domain Aliases

Εάν ο ιστότοπος ανταποκρίνεται σε πρόσθετα domains που έχουν προστεθεί στο Atomic στην καρτέλα `Domains` της εφαρμογής ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), όπως το `www.example.com`, προσθέστε και κάθε alias στη σελίδα διαμόρφωσης domains.