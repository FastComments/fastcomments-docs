Το widget σχολίων φορτώνει μια επέκταση μόνο όταν το script της προέρχεται από μια τοποθεσία που επιτρέπει ο λογαριασμός σας. Διαφορετικά η επέκταση παραλείπεται και το
υπόλοιπο του widget φορτώνει κανονικά.

Μια επέκταση φορτώνει όταν το `path` της είναι ένα από τα εξής:

- Σε ένα domain που έχει ρυθμιστεί για τον λογαριασμό σας, στη σελίδα <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a>.
- Ένα script που έχετε προσθέσει στα επιτρεπόμενα scripts σας.
- Σε ένα domain που έχετε προσθέσει στα επιτρεπόμενα domains σας, ή σε υποτομέα του.
- Στο `localhost`, για ανάπτυξη.

#### Επιτροπή Scripts και Domains

Αν φιλοξενείτε τις επεκτάσεις σας κάπου αλλού εκτός από τον δικό σας ιστότοπο, για παράδειγμα σε ένα CDN, προσθέστε αυτή την τοποθεσία στη
σελίδα <a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a>. Αυτή η σελίδα δεν βρίσκεται στο
μενού του dashboard. Μπορείτε επίσης να τη βρείτε πληκτρολογώντας `extension` στο πλαίσιο αναζήτησης στο πάνω μέρος του dashboard. Πρέπει να είστε διαχειριστής
λογαριασμού για να την ανοίξετε.

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='Σελίδα Extension Sources με λίστα επιτρεπόμενων scripts και λίστα επιτρεπόμενων domains, το καθένα με πεδίο για προσθήκη άλλου'; title='Extension Sources' app-screenshot-end]

Υπάρχουν δύο λίστες:

- Τα **Allowed Scripts** επιτρέπουν ένα script με την πλήρη διεύθυνση `https` του, όπως `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`.
  Το query string αγνοείται, οπότε μπορείτε να προσθέσετε κάτι όπως `?v=2` στο `path` για να παρακάμψετε τις caches.
- Τα **Allowed Domains** επιτρέπουν κάθε script σε ένα domain και τους υποτομείς του, όπως `static.example.com`.

Κάθε λίστα μπορεί να έχει έως 100 εγγραφές. Δεν χρεώνονται ως domains, και το widget σχολίων δεν μπορεί να χρησιμοποιηθεί σε αυτά εκτός αν είναι επίσης
ρυθμισμένα κάτω από τα My Domains.

Οι αλλαγές μπορεί να χρειαστούν έως ένα λεπτό για να τεθούν σε ισχύ.

#### Δημόσια CDNs

Οι επεκτάσεις μπορούν να διαβάσουν και να αλλάξουν τα πάντα στο widget σχολίων, οπότε επιτρέψτε μόνο τοποθεσίες που εμπιστεύεστε.

Δημόσια CDNs και hosts αρχείων όπως τα `cdn.jsdelivr.net`, `unpkg.com` και `raw.githubusercontent.com` δεν μπορούν να προστεθούν ως domain, επειδή ο καθένας
μπορεί να δημοσιεύσει script εκεί. Προσθέστε αντί αυτού τη διεύθυνση του script σας στα Allowed Scripts, και συμπεριλάβετε μια έκδοση σε αυτήν αν το CDN το υποστηρίζει.

#### Χρήση του API

Και οι δύο λίστες αποτελούν μέρος του αντικειμένου `Tenant`, ως `allowedExtensionScripts` και `allowedExtensionDomains`. Μπορείτε να τις ορίσετε
κατά τη <a href="/guide-api.html#tenant-post">δημιουργία</a> ή την <a href="/guide-api.html#tenant-patch">ενημέρωση</a> ενός tenant.

#### Η Επέκτασή μου Δεν Φορτώνει

Ελέγξτε ότι:

- Το `path` ξεκινά με `https://`.
- Το domain στο `path` είναι ρυθμισμένο για τον λογαριασμό σας, ή το script ή το domain του είναι καταγεγραμμένο στη σελίδα Extension Sources.
- Το `tenantId` στη ρύθμιση του widget είναι ο λογαριασμός στον οποίο το προσθέσατε.
- Η διεύθυνση στα Allowed Scripts έχει το ίδιο path με αυτό που χρησιμοποιείτε, συμπεριλαμβανομένων των κεφαλαίων και πεζών γραμμάτων.