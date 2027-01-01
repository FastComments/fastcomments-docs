Το προσαρμοσμένο JavaScript εφαρμόζεται σε ολόκληρο το έργο, συμπεριλαμβανομένων όλων των workspaces και γλωσσών. Για να εμφανίζονται σχόλια μόνο σε ορισμένα άρθρα, αντικαταστήστε τη συνάρτηση `shouldShowComments` στον κώδικα από το [Βήμα 2](#document360-add-javascript). Η συνάρτηση λαμβάνει τη διαδρομή του άρθρου και επιστρέφει `true` για εμφάνιση σχολίων ή `false` για απόκρυψή τους.

Το slug ενός άρθρου είναι το τελευταίο τμήμα του URL του. Για παράδειγμα, το slug του `docs.example.com/docs/set-up-billing` είναι `set-up-billing`.

#### Εξαίρεση Άρθρων

[inline-code-attrs-start title = 'Απόκρυψη Σχολίων σε Επιλεγμένα Άρθρα'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Συμπερίληψη Μόνο Επιλεγμένων Άρθρων

[inline-code-attrs-start title = 'Εμφάνιση Σχολίων Μόνο σε Επιλεγμένα Άρθρα'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Περιορισμός Σχολίων σε Ένα Workspace

Σε ένα έργο με περισσότερα από ένα workspaces, το URL του άρθρου μπορεί να περιέχει το slug του workspace, όπως στο `docs.example.com/v1/docs/set-up-billing`. Αντικαταστήστε το `/v1/` με το τμήμα διαδρομής του workspace σας:

[inline-code-attrs-start title = 'Εμφάνιση Σχολίων σε Ένα Workspace'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

Οι `Συνθήκες συμπερίληψης/εξαίρεσης κώδικα` (`Code inclusion/exclusion conditions`) στις `Συνδέσεις` (`Connections`) > `Ενσωματώσεις` (`Integrations`) ισχύουν για τις ενσωματώσεις. Δεν ισχύουν για κώδικα στην καρτέλα `JavaScript`.