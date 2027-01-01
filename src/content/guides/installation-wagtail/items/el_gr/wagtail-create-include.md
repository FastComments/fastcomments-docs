Δημιουργήστε ένα template που περιέχει μόνο τον κώδικα του widget, ώστε να μπορούν να το χρησιμοποιούν διάφοροι τύποι σελίδων. Σε ένα project που δημιουργήθηκε με `wagtail start mysite`, τα templates του project βρίσκονται στο `mysite/templates/`. Δημιουργήστε το `mysite/templates/includes/fastcomments.html` με το παρακάτω περιεχόμενο:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

Αντικαταστήστε το `demo` με το tenant ID σας, το οποίο εμφανίζεται στο [code snippet στον λογαριασμό σας στο FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Αν ο λογαριασμός σας στο FastComments βρίσκεται στην περιοχή της ΕΕ, φορτώστε το script από το `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` και προσθέστε το `region: 'eu'` στο αντικείμενο ρυθμίσεων.

#### Τιμές στο Template

- Το `page.pk` είναι το ID της σελίδας. Χρησιμοποιείται ως [urlId](/guide-customizations-and-configuration.html#url-id), το οποίο ταυτοποιεί το νήμα σχολίων. Το νήμα παραμένει συνδεδεμένο με τη σελίδα όταν αλλάζει το slug της.
- Το `fullpageurl` εξάγει το απόλυτο URL της σελίδας. Το FastComments το χρησιμοποιεί στα email ειδοποιήσεων και στους συνδέσμους moderation.
- Το `page.title` αποθηκεύεται μαζί με το νήμα για χρήση στα εργαλεία moderation.

Το φίλτρο `stringformat:"s"` εξάγει το ID χωρίς μορφοποίηση αριθμών. Με την ενεργοποιημένη ρύθμιση `USE_THOUSAND_SEPARATOR` του Django, το `{{ page.pk }}` μπορεί να αποδοθεί ως `1,234`, κάτι που θα άλλαζε την ταυτότητα του νήματος. Το φίλτρο `escapejs` διαφεύγει εισαγωγικά και άλλους χαρακτήρες, ώστε ένας τίτλος ή ένα URL να μην μπορεί να "σπάσει" το JavaScript string.

#### Hostname του Ιστότοπου

Το Wagtail δημιουργεί το απόλυτο URL από τα `Hostname` και `Port` της εγγραφής του ιστότοπου, η οποία επεξεργάζεται στο Wagtail admin στο `Settings` → `Sites`. Ένα νέο project Wagtail έχει μια εγγραφή ιστότοπου με hostname `localhost`. Ορίστε το hostname στον δικό σας τομέα, και ορίστε τη θύρα σε `443` αν ο ιστότοπος χρησιμοποιεί HTTPS. Με οποιαδήποτε άλλη θύρα, το Wagtail δημιουργεί URL που ξεκινούν με `http://`.

Το Wagtail δεν επιστρέφει URL για μια σελίδα που δεν ανήκει σε καμία εγγραφή ιστότοπου. Το template παραλείπει το `url` σε αυτή την περίπτωση.

#### Προεπισκοπήσεις

Το Wagtail ορίζει το `request.is_preview` σε true όταν ένας συντάκτης κάνει προεπισκόπηση μιας σελίδας, και το template δεν εξάγει το widget στις προεπισκοπήσεις. Μια νέα σελίδα που δεν έχει αποθηκευτεί δεν έχει ακόμη ID, οπότε η προεπισκόπησή της δεν έχει νήμα για φόρτωση. Χρησιμοποιήστε τη δημοσιευμένη σελίδα για να ελέγξετε το widget.