Αντιγράψτε το παρακάτω απόσπασμα. Αν το `tenantId` είναι `demo`, συνδεθείτε στον λογαριασμό σας στο FastComments και επαναφορτώστε αυτή τη σελίδα ώστε το απόσπασμα να περιέχει το tenant ID σας.

[inline-code-attrs-start title = 'Απόσπασμα σελίδας FastComments για LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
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
                urlId: pageWindow.location.pathname,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Στη συνέχεια:

1. Επικολλήστε το απόσπασμα στο πλαίσιο `Embeddable script` στο sideform.
2. Κάντε κλικ στο `Update`.
3. Κάντε κλικ στο `Save` για να αποθηκεύσετε τη σελίδα.

Το LearnWorlds εμφανίζει τα embeds μόνο αφού ενημερωθεί η σελίδα ή κατά την προεπισκόπηση, οπότε η περιοχή σχολίων ενδέχεται να μην εμφανίζεται στον επεξεργαστή μέχρι τότε.

Το απόσπασμα χρησιμοποιεί τη διαδρομή της σελίδας ως `urlId`, οπότε το ίδιο απόσπασμα μπορεί να επικολληθεί σε πολλές σελίδες και κάθε σελίδα αποκτά το δικό της νήμα σχολίων.