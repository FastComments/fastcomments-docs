Ανοίγει ο επεξεργαστής snippet. Πάνω από την περιοχή περιεχομένου, επιλέξτε `Code View` και, στη συνέχεια, επικολλήστε τον παρακάτω κώδικα στην περιοχή περιεχομένου:

[inline-code-attrs-start title = 'DropInBlog FastComments Smart Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    window.fcConfigs = [{
        target: '#fastcomments-widget',
        tenantId: 'demo'
    }];
</script>
[inline-code-end]

Όταν είστε συνδεδεμένοι στο FastComments, το snippet περιέχει το tenant ID σας στη θέση του `demo`. Αν εξακολουθεί να εμφανίζει `tenantId: 'demo'`, συνδεθείτε και επαναφορτώστε αυτή τη σελίδα, ή αντικαταστήστε το `demo` με το tenant ID σας.

Στο `Snippet Name` στα δεξιά, εισαγάγετε ένα όνομα όπως `FastComments`. Το όνομα εμφανίζεται μόνο μέσα στο DropInBlog. Αφήστε το `Active` ενεργοποιημένο.

<div class="screenshot white-bg">
    <div class="title">Ο κώδικας FastComments στον επεξεργαστή Snippet</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="Ο κώδικας FastComments επικολλημένος στο Code View του επεξεργαστή Smart Snippet του DropInBlog" />
</div>

Όταν αποθηκευτεί το snippet, ο επεξεργαστής αναδιαμορφώνει τον κώδικα και προσθέτει ένα `<br>` μέσα στο `<div>`. Αυτό δεν επηρεάζει την ενότητα σχολίων.