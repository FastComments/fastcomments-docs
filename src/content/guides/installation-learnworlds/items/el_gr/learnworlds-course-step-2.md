Αντιγράψτε το παρακάτω απόσπασμα. Αν το `tenantId` είναι `demo`, συνδεθείτε στον λογαριασμό σας FastComments και επαναφορτώστε αυτή τη σελίδα ώστε το απόσπασμα να περιέχει το tenant ID σας.

[inline-code-attrs-start title = 'Απόσπασμα FastComments για μάθημα LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Αλλάξτε αυτή την τιμή για κάθε δραστηριότητα Embed. Κάθε τιμή αποτελεί ξεχωριστό νήμα σχολίων.
        var threadId = 'my-course-activity-1';

        function getPageWindow() {
            try {
                if (window.top.location.href) {
                    return window.top;
                }
            } catch (e) {}
            return window;
        }

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageWindow = getPageWindow();
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: threadId,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Πριν την επικόλληση, αλλάξτε την τιμή `threadId`. Η τιμή `threadId` περνάει στο widget ως `urlId`, το οποίο προσδιορίζει το νήμα σχολίων. Χρησιμοποιήστε διαφορετική τιμή για κάθε δραστηριότητα Embed, για παράδειγμα `intro-course-lesson-1`. Δύο δραστηριότητες με την ίδια τιμή εμφανίζουν τα ίδια σχόλια. Δείτε [URL ID](/guide-customizations-and-configuration.html#url-id) για λεπτομέρειες.

Επικολλήστε το απόσπασμα στο πεδίο κώδικα της δραστηριότητας μάθησης Embed και κάντε κλικ στο `Save`.

Το απόσπασμα διαβάζει τη διεύθυνση και τον τίτλο της σελίδας από το παράθυρο του προγράμματος περιήγησης κορυφαίου επιπέδου όταν αυτό είναι δυνατόν, και από το δικό του παράθυρο διαφορετικά. Αυτές οι τιμές αποθηκεύονται με κάθε σχόλιο και χρησιμοποιούνται για συνδέσμους στις ειδοποιήσεις και στον πίνακα εποπτείας.