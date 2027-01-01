Αυτά τα βήματα ισχύουν για εφαρμογές Softr Classic.

Ένα μπλοκ Item Details εμφανίζει κάθε εγγραφή στην ίδια σελίδα. Η εγγραφή επιλέγεται μέσω του URL, για παράδειγμα `https://yourapp.softr.app/item-details?recordId=XXXXX`. Ένα μπλοκ Custom Code σε αυτή τη σελίδα εξυπηρετεί όλες τις εγγραφές, και ο κώδικας χρησιμοποιεί το αναγνωριστικό της εγγραφής για να εντοπίσει το νήμα σχολίων.

1. Ανοίξτε τη σελίδα που περιέχει το μπλοκ Item Details στο Softr Studio.
2. Προσθέστε ένα μπλοκ κάτω από το μπλοκ Item Details, και επιλέξτε `Static`, και μετά `Custom code`.
3. Ανοίξτε τις ρυθμίσεις του μπλοκ και επικολλήστε τον ακόλουθο κώδικα:

[inline-code-attrs-start title = 'Κώδικας FastComments για Softr Item Details'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Τα SEO URLs του Softr τελειώνουν σε /r/ ακολουθούμενα από το αναγνωριστικό της εγγραφής.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // Χωρίς εγγραφή δεν υπάρχει νήμα για εμφάνιση.
        if (!recordId) {
            return;
        }

        window.fcConfigs = [{
            tenantId: 'demo',
            urlId: 'softr-record-' + recordId,
            url: window.location.href,
            pageTitle: document.title
        }];
    })();
</script>
[inline-code-end]

Αντικαταστήστε το `demo` με το tenant ID σας, το οποίο εμφανίζεται στη [σελίδα κωδικού λογαριασμού](https://fastcomments.com/auth/my-account/get-acct-code).

Δημοσιεύστε την εφαρμογή, και μετά ανοίξτε δύο εγγραφές από τη λίστα σας. Κάθε εγγραφή έχει το δικό της νήμα σχολίων.

#### URLs εγγραφών

Το Softr τεκμηριώνει δύο μορφές URL για μια εγγραφή: την παράμετρο query `recordId`, και τη μορφή SEO `https://yourdomain.com/page-name/SEO-slug/r/recordID`. Ο κώδικας διαβάζει το αναγνωριστικό της εγγραφής από οποιαδήποτε από τις δύο μορφές.

Αν το URL δεν περιέχει αναγνωριστικό εγγραφής, ο κώδικας δεν εμφανίζει το widget.

#### Χρήση Πολλαπλών Σελίδων Item Details

Το νήμα αναγνωρίζεται από το αναγνωριστικό της εγγραφής και όχι από τη σελίδα. Αν δύο σελίδες Item Details εμφανίζουν την ίδια εγγραφή, και οι δύο δείχνουν τα ίδια σχόλια. Για να κρατήσετε τα νήματα ξεχωριστά, αλλάξτε το πρόθεμα `softr-record-` σε μία από τις σελίδες. Δείτε [URL ID](/guide-customizations-and-configuration.html#url-id) για λεπτομέρειες.