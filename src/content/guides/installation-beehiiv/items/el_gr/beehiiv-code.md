Ο ίδιος κώδικας χρησιμοποιείται και στα δύο builders, και σε κάθε σελίδα που πρέπει να έχει σχόλια:

[inline-code-attrs-start title = 'Κώδικας FastComments για beehiiv'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="fastcomments-container">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        (function () {
            if (window.fastCommentsTimer) {
                return;
            }

            var instance, renderedContainer, renderedPath;

            function render() {
                var container = document.getElementById('fastcomments-widget');
                var path = window.location.pathname;

                if (!container || !window.FastCommentsUI) {
                    return;
                }
                if (container === renderedContainer && path === renderedPath) {
                    return;
                }
                if (instance) {
                    instance.destroy();
                }

                renderedContainer = container;
                renderedPath = path;
                instance = window.FastCommentsUI(container, {
                    tenantId: 'demo',
                    urlId: path,
                    url: window.location.origin + path,
                    pageTitle: document.title
                });
            }

            window.fastCommentsTimer = setInterval(render, 500);
            render();
        })();
    </script>
</div>
[inline-code-end]

Αντικαταστήστε το `demo` με το tenant ID σας, το οποίο εμφανίζεται στη [σελίδα κωδικού λογαριασμού](https://fastcomments.com/auth/my-account/get-acct-code).

#### Νήματα σχολίων

Ο κώδικας χρησιμοποιεί τη διαδρομή της σελίδας, για παράδειγμα `/community`, ως `urlId` που προσδιορίζει το νήμα σχολίων. Οι παράμετροι query δεν αποτελούν μέρος της διαδρομής. Ένας αναγνώστης που ακολουθεί σύνδεσμο από email με παραμέτρους όπως `utm_source` βλέπει το ίδιο νήμα με έναν αναγνώστη που ανοίγει τη σελίδα απευθείας.

Αν το slug μιας σελίδας αλλάξει, η διαδρομή της αλλάζει και χρησιμοποιείται ένα νέο νήμα.

Αν ένας λογαριασμός FastComments χρησιμοποιείται για πολλαπλούς ιστότοπους beehiiv, προσθέστε ένα πρόθεμα που είναι διαφορετικό για κάθε ιστότοπο, για παράδειγμα `urlId: 'my-newsletter' + path`. Διαφορετικά, σελίδες με την ίδια διαδρομή και στους δύο ιστότοπους μοιράζονται ένα νήμα. Δείτε το [URL ID](/guide-customizations-and-configuration.html#url-id) για λεπτομέρειες.

#### Πλοήγηση χωρίς φόρτωση σελίδας

Η τεκμηρίωση του beehiiv δεν διευκρινίζει αν ένας δημοσιευμένος ιστότοπος φορτώνει νέο έγγραφο για κάθε σελίδα, ή αν τα scripts εκτελούνται ξανά όταν ένας επισκέπτης μετακινείται μεταξύ σελίδων. Ο κώδικας ελέγχει τη διαδρομή της σελίδας δύο φορές το δευτερόλεπτο. Όταν η διαδρομή αλλάζει, αφαιρεί το widget και φορτώνει το νήμα για τη νέα διαδρομή.