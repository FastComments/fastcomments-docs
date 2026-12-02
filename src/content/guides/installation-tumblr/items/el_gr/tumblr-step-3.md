Στο HTML του θέματος, βρείτε την ετικέτα κλεισίματος `{/block:Posts}`. Το Tumblr εμφανίζει όλα όσα βρίσκονται μεταξύ `{block:Posts}` και `{/block:Posts}` μία φορά για κάθε ανάρτηση. Επικολλήστε τον παρακάτω κώδικα απευθείας πριν από το `{/block:Posts}`:

[inline-code-attrs-start title = 'Κώδικας FastComments για Tumblr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

Όταν είστε συνδεδεμένοι στο FastComments, το απόσπασμα περιέχει το tenant ID σας στη θέση του `demo`. Αν εξακολουθεί να εμφανίζει `tenantId: 'demo'`, συνδεθείτε και επαναφορτώστε αυτή τη σελίδα, ή αντικαταστήστε το `demo` με το tenant ID σας.

Για να ελέγξετε το αποτέλεσμα, κάντε κλικ στο `Update Preview`. Όταν τελειώσετε, κάντε κλικ στο βέλος επιστροφής και μετά στο `Save`.

Ο κώδικας λειτουργεί ως εξής:

- Το `{block:PermalinkPage}` εμφανίζει τα περιεχόμενά του μόνο στις σελίδες μόνιμων συνδέσμων (permalink) των αναρτήσεων, ώστε το widget να μην προστίθεται σε σελίδες που εμφανίζουν πολλές αναρτήσεις.
- Το `{PostID}` είναι ο αριθμητικός αναγνωριστικός κωδικός της ανάρτησης και χρησιμοποιείται ως `urlId`. Το νήμα σχολίων παραμένει συνδεδεμένο με την ανάρτηση ακόμα κι αν ο μόνιμος σύνδεσμός της αλλάξει.
- Το `{JSPermalink}` εξάγει τον μόνιμο σύνδεσμο της ανάρτησης ως συμβολοσειρά JavaScript, συμπεριλαμβανομένων των εισαγωγικών. Αποθηκεύεται ως σύνδεσμος προς την ανάρτηση στις ειδοποιήσεις και στα εργαλεία διαχείρισης.

Για να τοποθετήσετε το widget αλλού στη σελίδα permalink, μετακινήστε τον κώδικα σε άλλη θέση μέσα στο μπλοκ `{block:Posts}`.