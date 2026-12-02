Η καρτέλα `Templates` στις ρυθμίσεις του blog περιλαμβάνει τις ενότητες `Header HTML` και `Footer HTML`. Το HubSpot εξάγει το Footer HTML μέσω της μεταβλητής HubL `standard_footer_includes`, την οποία τα πρότυπα σελίδων και blog πρέπει να τοποθετούν πριν από το κλείσιμο της ετικέτας `</body>`. Ο κώδικας που προστίθεται εκεί εκτελείται σε κάθε ανάρτηση χωρίς να χρειάζεται επεξεργασία του προτύπου ανάρτησης blog.

1. Στον λογαριασμό σας HubSpot, κάντε κλικ στο εικονίδιο ρυθμίσεων στην πάνω γραμμή πλοήγησης.
2. Στην αριστερή πλευρική γραμμή, μεταβείτε στο `Content` > `Blog`.
3. Αν ο λογαριασμός έχει περισσότερα από ένα blog, επιλέξτε το blog από το μενού dropdown `Current view`.
4. Κάντε κλικ στην καρτέλα `Templates`.
5. Επιλέξτε `Use custom header/footer HTML for blog posts`. Χωρίς αυτή την επιλογή, το Footer HTML εφαρμόζεται και στη σελίδα λίστας του blog, η οποία θα εμφάνιζε τότε ένα δικό της νήμα σχολίων.
6. Επικολλήστε το παρακάτω απόσπασμα στο footer HTML για τις αναρτήσεις blog.
7. Κάντε κλικ στο `Save` κάτω αριστερά.

[inline-code-attrs-start title = 'Απόσπασμα Footer HTML για Blog HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // Το widget εισάγεται μετά το πρώτο στοιχείο που ταιριάζει με αυτόν τον selector.
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

Αντικαταστήστε το `demo` με το tenant ID σας, το οποίο εμφανίζεται στο [απόσπασμα κώδικα στον λογαριασμό σας FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Το script τοποθετεί το widget μετά το πρώτο στοιχείο `<article>` της σελίδας. Αν το πρότυπο ανάρτησης blog σας δεν τυλίγει την ανάρτηση σε στοιχείο `<article>`, ορίστε το `afterSelector` σε έναν CSS selector που ταιριάζει με το στοιχείο μετά το οποίο πρέπει να εμφανίζονται τα σχόλια, όπως το container του σώματος της ανάρτησης. Αν δεν ταιριάζει κανένα στοιχείο, το widget προσαρτάται στο τέλος του στοιχείου `<main>`, ή στο τέλος της σελίδας όταν δεν υπάρχει στοιχείο `<main>`.

Αν υπάρχει ήδη στοιχείο με ID `fastcomments-widget` στη σελίδα, το script εμφανίζει το widget μέσα σε αυτό το στοιχείο.

Το `urlId` ορίζεται στη διαδρομή της σελίδας, ώστε κάθε ανάρτηση να έχει το δικό της νήμα σχολίων, και οι παράμετροι query ή ένας διαφορετικός τομέας δεν δημιουργούν ξεχωριστό νήμα. Η αλλαγή του URL slug μιας ανάρτησης αλλάζει τη διαδρομή της, κάτι που ξεκινά ένα νέο, κενό νήμα για αυτή την ανάρτηση. Η μέθοδος του [προγραμματισμένου προτύπου ανάρτησης blog](#hubspot-blog-post-template) ταυτοποιεί τα νήματα με το ID της ανάρτησης αντί αυτού.