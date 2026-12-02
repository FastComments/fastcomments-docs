Ανοίξτε το πρότυπο της καταχώρησης και προσθέστε τον παρακάτω κώδικα εκεί όπου πρέπει να εμφανίζονται τα σχόλια, συνήθως μετά το σώμα της καταχώρησης.

[inline-code-attrs-start title = 'Απόσπασμα προτύπου καταχώρησης Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ entry.id }}',
        url: '{{ entry.url|e('js') }}',
        pageTitle: '{{ entry.title|e('js') }}'
    });
</script>
[inline-code-end]

Αντικαταστήστε το `demo` με το tenant ID σας, το οποίο εμφανίζεται στο [απόσπασμα κώδικα στον λογαριασμό σας στο FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Αν το πρότυπο επεκτείνει ένα layout με `{% extends %}`, τοποθετήστε τον κώδικα μέσα στο `{% block %}` που εξάγει το περιεχόμενο της σελίδας. Το Twig δεν επιτρέπει σε ένα πρότυπο που επεκτείνει άλλο πρότυπο να εξάγει περιεχόμενο εκτός από blocks.

Το απόσπασμα χρησιμοποιεί αυτές τις ιδιότητες της καταχώρησης:

- `entry.id`: το element ID της καταχώρησης. Χρησιμοποιείται ως [urlId](/guide-customizations-and-configuration.html#url-id), ώστε το νήμα να παραμένει συνδεδεμένο με την καταχώρηση όταν αλλάζει το slug της ή το `Entry URI Format` της ενότητας.
- `entry.url`: η πλήρης διεύθυνση URL της καταχώρησης. Το FastComments τη χρησιμοποιεί για να συνδέει την καταχώρηση από τα email ειδοποιήσεων και τη σελίδα διαχείρισης.
- `entry.title`: ο τίτλος της καταχώρησης, ο οποίος αποθηκεύεται μαζί με το νήμα για χρήση στα εργαλεία διαχείρισης.

Το φίλτρο `e('js')` διαφεύγει τις τιμές ώστε τα εισαγωγικά σε έναν τίτλο ή URL να μην χαλάσουν το αλφαριθμητικό JavaScript.

Αποθηκεύστε το πρότυπο και φορτώστε μια καταχώρηση από την ενότητα. Το widget σχολίων εμφανίζεται εκεί όπου προστέθηκε ο κώδικας.