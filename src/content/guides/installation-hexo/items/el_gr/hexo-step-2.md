Αντιγράψτε τον παρακάτω κώδικα στο `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Hexo FastComments Script'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo.extend.injector.register('body_end', `
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.createElement('div');
        container.id = 'fastcomments-widget';
        var article = document.querySelector('article');
        if (article) {
            article.insertAdjacentElement('afterend', container);
        } else {
            document.body.appendChild(container);
        }
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
`, 'post');
[inline-code-end]

Αν είστε συνδεδεμένοι στο FastComments, το παραπάνω snippet περιέχει το tenant ID σας. Διαφορετικά, αντικαταστήστε το `demo` με το tenant ID σας.

Το script συμπεριφέρεται ως εξής:

- Το `hexo.extend.injector.register` εισάγει το HTML πριν από το κλείσιμο της ετικέτας `</body>` σε κάθε παραγόμενη σελίδα.
- Το τρίτο όρισμα, `post`, περιορίζει την εισαγωγή στις σελίδες των άρθρων, δηλαδή στις σελίδες όπου ο helper `is_post()` του Hexo επιστρέφει `true`. Οι σελίδες αρχικής, αρχείου, κατηγορίας, ετικέτας και ανεξάρτητες σελίδες δεν λαμβάνουν το widget. Ένα άρθρο που ορίζει διαφορετικό `layout` στο front-matter του αντιστοιχίζεται σε αυτό το όνομα layout αντί για `post`.
- Το container του widget τοποθετείται μετά το πρώτο στοιχείο `<article>` της σελίδας. Αν το theme δεν χρησιμοποιεί στοιχείο `<article>`, το container προστίθεται στο τέλος του σώματος της σελίδας.
- Το `urlId` ορίζεται στη διαδρομή του άρθρου, για παράδειγμα `/2026/01/15/hello-world/`. Το νήμα σχολίων ενός άρθρου ταυτοποιείται από αυτή τη διαδρομή, οπότε το ίδιο νήμα φορτώνει τόσο στον τοπικό διακομιστή προεπισκόπησης όσο και στον αναπτυγμένο ιστότοπο. Αν αλλάξετε αργότερα τις ρυθμίσεις `permalink` ή `root` στο `_config.yml`, οι διαδρομές αλλάζουν και τα υπάρχοντα νήματα δεν αντιστοιχίζονται πλέον στα άρθρα τους.

Οι εισαγόμενες τιμές δημιουργούνται μία φορά κατά την εκκίνηση του Hexo, οπότε ο κώδικας διαβάζει τη διαδρομή της σελίδας στον browser με το `window.location.pathname` αντί να χρησιμοποιεί μεταβλητές template όπως το `page.path`.