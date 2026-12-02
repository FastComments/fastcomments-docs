Στη διαχείριση του WordPress, μεταβείτε στο `Plugins > Add Plugin`, αναζητήστε το `FastComments`, κάντε κλικ στο `Install Now` και στη συνέχεια στο `Activate`. Το πρόσθετο μπορεί επίσης να ληφθεί από το [wordpress.org](https://wordpress.org/plugins/fastcomments/) και να μεταφορτωθεί μέσω `Plugins > Add Plugin > Upload Plugin`.

Μετά την ενεργοποίηση, κάντε κλικ στο `FastComments` στο μενού διαχείρισης. Η διαδικασία εγκατάστασης ρωτά αν ο λογαριασμός σας βρίσκεται στην ΕΕ, συνδέει τον ιστότοπο με έναν λογαριασμό FastComments και μπορεί να μεταφορτώσει τα υπάρχοντα σχόλια WordPress του ιστότοπου. Κρατήστε τη σελίδα εγκατάστασης ανοιχτή μέχρι να ολοκληρωθεί η μεταφόρτωση. Κάθε βήμα εγκατάστασης, καθώς και η διαχείριση, οι ειδοποιήσεις και το SSO, περιγράφονται στον [οδηγό WordPress](/guide-installation-wordpress.html).

#### Πολιτικές Προσθέτων του Pagely

Το FastComments δεν βρίσκεται στη [λίστα απαγορευμένων προσθέτων](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed) του Pagely.

Το Pagely [ενημερώνει αυτόματα τα πρόσθετα του WordPress](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), οπότε οι νέες εκδόσεις του πρόσθετου FastComments εγκαθίστανται χωρίς χειροκίνητες ενημερώσεις.

#### Απαιτήσεις Δικτύου

Όλη η επικοινωνία μεταξύ του πρόσθετου και του FastComments γίνεται μέσω εξερχόμενου HTTPS από τον διακομιστή WordPress προς το `fastcomments.com`, ή το `eu.fastcomments.com` για λογαριασμούς ΕΕ. Τα σχόλια συγχρονίζονται πίσω στο WordPress μέσω polling του FastComments από τον διακομιστή WordPress, οπότε το FastComments δεν ανοίγει εισερχόμενες συνδέσεις προς τον ιστότοπο. Το Pagely απαιτεί ticket υποστήριξης και καταχώρηση IP allowlist στο WAF του μόνο για [εισερχόμενες συνδέσεις από εξωτερικά συστήματα](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), οπότε δεν χρειάζεται αίτημα προς την υποστήριξη του Pagely για το FastComments.