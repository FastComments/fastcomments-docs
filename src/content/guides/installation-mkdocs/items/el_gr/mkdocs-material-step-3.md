Αντιγράψτε τον παρακάτω κώδικα στο `docs/javascripts/fastcomments.js`:

[inline-code-attrs-start title = 'docs/javascripts/fastcomments.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var element = null;
    var config = null;
    var instance = null;
    var scriptAdded = false;

    function isDark() {
        return document.body.getAttribute('data-md-color-scheme') === 'slate';
    }

    function render() {
        var nextElement = document.getElementById('fastcomments-widget');
        if (nextElement === element) {
            return;
        }
        if (instance) {
            instance.destroy();
            instance = null;
        }
        element = nextElement;
        if (!element) {
            return;
        }
        var page = JSON.parse(element.getAttribute('data-page'));
        config = {
            tenantId: 'demo',
            urlId: page.urlId,
            pageTitle: page.pageTitle,
            hasDarkBackground: isDark()
        };
        if (page.url) {
            config.url = page.url;
        }
        instance = window.FastCommentsUI(element, config);
    }

    function onPageReady() {
        if (window.FastCommentsUI) {
            render();
            return;
        }
        if (scriptAdded || !document.getElementById('fastcomments-widget')) {
            return;
        }
        scriptAdded = true;
        var script = document.createElement('script');
        script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
        script.onload = render;
        document.body.appendChild(script);
    }

    new MutationObserver(function () {
        if (!instance || config.hasDarkBackground === isDark()) {
            return;
        }
        config.hasDarkBackground = isDark();
        instance = instance.update(config);
    }).observe(document.body, {
        attributes: true,
        attributeFilter: ['data-md-color-scheme']
    });

    if (window.document$) {
        window.document$.subscribe(onPageReady);
    } else if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', onPageReady);
    } else {
        onPageReady();
    }
})();
[inline-code-end]

Αντικαταστήστε το `demo` με το tenant ID σας, το οποίο εμφανίζεται στο [code snippet στον λογαριασμό σας στο FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Εάν ο λογαριασμός σας βρίσκεται στην περιοχή της ΕΕ, αλλάξτε τη διεύθυνση του script σε `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` και προσθέστε `region: 'eu'` στο αντικείμενο `config`.

#### Άμεση Φόρτωση

Όταν η λειτουργία `navigation.instant` είναι ενεργοποιημένη, το Material for MkDocs αντικαθιστά το περιεχόμενο της σελίδας χωρίς επαναφόρτωση της σελίδας και εκτελεί ξανά τα scripts μέσα στο αντικατεστημένο περιεχόμενο. Ο κώδικας του FastComments βρίσκεται σε ξεχωριστό αρχείο, εκτός του αντικατεστημένου περιεχομένου, ώστε η άμεση πλοήγηση να μην τον εκτελεί ξανά.

Το Material for MkDocs παρέχει το observable `document$`, το οποίο εκπέμπει μετά την πρώτη φόρτωση της σελίδας και μετά από κάθε άμεση πλοήγηση. Σε κάθε συμβάν, ο κώδικας αφαιρεί το widget της προηγούμενης σελίδας και δημιουργεί ένα για τη νέα σελίδα. Το `embed-v2.min.js` φορτώνεται μία φορά, στην πρώτη σελίδα που έχει ενεργοποιημένα τα σχόλια. Εάν το `document$` δεν είναι διαθέσιμο, ο κώδικας εκτελείται όταν η σελίδα έχει φορτώσει.

#### Σκοτεινή Λειτουργία

Το Material for MkDocs αποθηκεύει το ενεργό χρωματικό σχήμα στο attribute `data-md-color-scheme` του στοιχείου `<body>`. Ο κώδικας ορίζει το `hasDarkBackground` από αυτό το attribute και ενημερώνει το widget όταν ένας επισκέπτης χρησιμοποιεί τον διακόπτη παλέτας.

Το `slate` είναι το σκοτεινό χρωματικό σχήμα του θέματος. Εάν ο ιστότοπός σας χρησιμοποιεί ένα προσαρμοσμένο σκοτεινό σχήμα, αντικαταστήστε το `slate` στη συνάρτηση `isDark` με το όνομα αυτού του σχήματος.