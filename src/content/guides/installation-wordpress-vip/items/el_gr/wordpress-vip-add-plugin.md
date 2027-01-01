Στο WordPress VIP, τα plugins δεν μπορούν να εγκατασταθούν, να ενημερωθούν ή να διαγραφούν από το WordPress admin. Προστίθενται με το commit των αρχείων τους στον κατάλογο `/plugins` του wpcomvip repository της εφαρμογής ([Add a plugin](https://docs.wpvip.com/plugins/installing-plugins/)). Το WordPress VIP ζητά ξεχωριστό pull request για κάθε plugin.

Κάθε περιβάλλον (environment) κάνει deploy από ένα branch του repository. Το branch εμφανίζεται στο VIP Dashboard στο `Code > Repository Management` για το επιλεγμένο περιβάλλον. Στις παρακάτω εντολές, αντικαταστήστε το `<repository>` με το όνομα του repository και το `<non-production-branch>` με το branch που κάνει deploy σε μη-production περιβάλλον:

[inline-code-attrs-start title = 'Προσθήκη του FastComments Plugin'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

Το αρχείο είναι η τρέχουσα έκδοση από το [wordpress.org](https://wordpress.org/plugins/fastcomments/). Αποσυμπιέζεται στο `plugins/fastcomments`, και το κύριο αρχείο του plugin είναι το `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

Ανοίξτε ένα pull request από το `add/fastcomments` προς το μη-production branch. Η συγχώνευσή του κάνει deploy τον κώδικα σε αυτό το περιβάλλον. Μετά τη δοκιμή, ανοίξτε ένα δεύτερο pull request από το `add/fastcomments` προς το branch που κάνει deploy στο production.

Αυτά τα βήματα ισχύουν για περιβάλλοντα που χρησιμοποιούν Default Deployment. Ένα περιβάλλον που χρησιμοποιεί Custom Deployment κάνει deploy κώδικα από άλλο repository. Σε αυτή την περίπτωση, προσθέστε το plugin στον κατάλογο `/plugins` εκεί.

#### Filesystem

Τα containers της εφαρμογής στο WordPress VIP είναι read-only, και τα plugins που γράφουν αρχεία στο τοπικό filesystem δεν λειτουργούν χωρίς αλλαγές ([Plugin incompatibilities](https://docs.wpvip.com/plugins/incompatibilities/)). Το FastComments plugin δεν γράφει αρχεία. Αποθηκεύει τις ρυθμίσεις του ως WordPress options και την κατάσταση του sync σε δύο πίνακες βάσης δεδομένων, `fastcomments_comment_ids` και `fastcomments_event_ids`, με το πρόθεμα πινάκων του site.

#### Εξερχόμενα Αιτήματα

Όλη η επικοινωνία μεταξύ του plugin και του FastComments είναι εξερχόμενο HTTPS από τον διακομιστή WordPress προς το `fastcomments.com`, ή `eu.fastcomments.com` για λογαριασμούς ΕΕ, μέσω του WordPress HTTP API. Το FastComments δεν ανοίγει εισερχόμενες συνδέσεις προς το site.

Το plugin στέλνει αυτά τα αιτήματα κατά τη ρύθμιση, όταν εκτελείται το sync, όταν ένας διαχειριστής χρησιμοποιεί τις ρυθμίσεις sync και SSO του plugin, και, με ενεργοποιημένο το SSO, όταν δημιουργείται ή τροποποιείται ένας χρήστης WordPress. Δεν στέλνει αιτήματα στο FastComments κατά την εμφάνιση μιας ανάρτησης. Το browser του επισκέπτη φορτώνει τα σχόλια.