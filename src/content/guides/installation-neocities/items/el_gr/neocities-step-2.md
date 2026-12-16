Επικολλήστε τον παρακάτω κώδικα στο αρχείο στη θέση όπου ανήκει η ενότητα σχολίων, για παράδειγμα αμέσως πριν από την κλείουσα ετικέτα `</body>`:

[inline-code-attrs-start title = 'Κώδικας FastComments για Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

Όταν είστε συνδεδεμένοι στο FastComments, το snippet περιέχει το tenant ID σας αντί για `demo`. Αν εξακολουθεί να εμφανίζει `tenantId: 'demo'`, συνδεθείτε και επαναφορτώστε αυτή τη σελίδα, ή αντικαταστήστε το `demo` με το tenant ID σας.

Το `<div>` είναι το κοντέινερ στο οποίο αποδίδεται το widget. Για να τοποθετήσετε την ενότητα σχολίων αλλού στη σελίδα, μετακινήστε το `<div>` και κρατήστε τις δύο ετικέτες `<script>` μετά από αυτό.