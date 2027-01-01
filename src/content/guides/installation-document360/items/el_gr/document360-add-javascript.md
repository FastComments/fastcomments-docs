1. Στη πύλη της βάσης γνώσεων, μεταβείτε στο `Settings` > `Knowledge base site`.
2. Στο αριστερό παράθυρο πλοήγησης, ανοίξτε το `Site customization` και κάντε κλικ στο `Custom CSS & JavaScript`.
3. Επιλέξτε την καρτέλα `JavaScript`.
4. Επικολλήστε τον παρακάτω κώδικα. Αν ο editor περιέχει ήδη κώδικα, επικολλήστε τον μετά από τον υπάρχοντα κώδικα.

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // Ο κωδικός γλώσσας της προεπιλεγμένης γλώσσας της βάσης γνώσεών σας.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Επιστρέψτε false για να αποκρύψετε τα σχόλια σε ένα άρθρο.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Μόνο οι σελίδες άρθρων περιέχουν ένα στοιχείο d360-article-content.
        if (!window.FastCommentsUI || !main || !document.querySelector('d360-article-content')) {
            return;
        }

        var path = window.location.pathname
            .replace('/' + DEFAULT_LANGUAGE + '/', '/')
            .replace(/\/+$/, '');
        if (path === currentPath && container && container.isConnected) {
            return;
        }

        if (instance) {
            instance.destroy();
            instance = null;
        }
        if (container) {
            container.remove();
            container = null;
        }
        currentPath = path;

        if (!shouldShowComments(path)) {
            return;
        }

        container = document.createElement('div');
        main.appendChild(container);
        instance = window.FastCommentsUI(container, {
            tenantId: TENANT_ID,
            urlId: path,
            url: window.location.origin + window.location.pathname
        });
    }

    window.addEventListener('articleload', render);

    var script = document.createElement('script');
    script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
    script.onload = render;
    document.head.appendChild(script);
})();
[inline-code-end]

5. Αντικαταστήστε το `demo` με το tenant ID σας, το οποίο εμφανίζεται στο [απόσπασμα κώδικα στον λογαριασμό σας στο FastComments](https://fastcomments.com/auth/my-account/get-acct-code).
6. Αν η προεπιλεγμένη γλώσσα της βάσης γνώσεών σας δεν είναι τα Αγγλικά, αντικαταστήστε το `en` με τον κωδικό γλώσσας της.
7. Κάντε κλικ στο `Save`.

Η καρτέλα `JavaScript` δέχεται μόνο JavaScript. Μην προσθέτετε ετικέτες `<script>` γύρω από τον κώδικα.

Αν ο λογαριασμός σας στο FastComments βρίσκεται στην περιοχή της ΕΕ, φορτώστε το script από το `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` και προσθέστε `region: 'eu'` στο αντικείμενο που περνάτε στο `window.FastCommentsUI`.

Ο κώδικας συμπεριφέρεται ως εξής:

- Το script του FastComments φορτώνεται μία φορά. Το Document360 ενεργοποιεί το συμβάν `articleload` κάθε φορά που ενημερώνεται το περιεχόμενο ενός άρθρου, και το `render` εκτελείται σε κάθε συμβάν.
- Όταν ο αναγνώστης ανοίγει άλλο άρθρο, το προηγούμενο widget αφαιρείται με το `destroy()` και δημιουργείται νέο widget για το νέο άρθρο.
- Το widget τοποθετείται στο τέλος της κύριας περιοχής περιεχομένου, κάτω από το άρθρο, την προτροπή σχολίων και τα σχετικά άρθρα.
- Η αρχική σελίδα δεν περιέχει άρθρο, οπότε το widget δεν εμφανίζεται εκεί.

Το ID στοιχείου `main-content` και το όνομα στοιχείου `d360-article-content` προέρχονται από τη σήμανση των ιστότοπων του Document360 και δεν περιγράφονται στην τεκμηρίωση του Document360. Αν το widget σταματήσει να εμφανίζεται μετά από μια ενημέρωση του Document360, ελέγξτε ότι και τα δύο εξακολουθούν να υπάρχουν σε μια σελίδα άρθρου.