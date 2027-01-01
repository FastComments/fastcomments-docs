Αντιγράψτε τον παρακάτω κώδικα στο `theme_overrides/article.html`:

[inline-code-attrs-start title = 'theme_overrides/article.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "!theme/article.html" %}

{% block content %}
{{ super() }}
{% if article.status != "draft" and article.comments|default("true")|lower != "false" %}
<div id="fastcomments-widget" class="body"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: {{ article.slug|tojson }},
        {% if SITEURL.startswith("http") %}
        url: {{ (SITEURL ~ "/" ~ article.url)|tojson }},
        {% endif %}
        pageTitle: {{ article.title|striptags|tojson }}
    });
</script>
{% endif %}
{% endblock %}
[inline-code-end]

Αντικαταστήστε το `demo` με το tenant ID σας, το οποίο εμφανίζεται στο [code snippet στον λογαριασμό σας στο FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Αν ο λογαριασμός σας βρίσκεται στην περιοχή της ΕΕ, αλλάξτε τη διεύθυνση του script σε `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` και προσθέστε `region: 'eu'` στο αντικείμενο ρυθμίσεων.

Το template λειτουργεί ως εξής:

- Το `{% extends "!theme/article.html" %}` επεκτείνει το template άρθρου του ενεργού θέματος. Το `{{ super() }}` εμφανίζει το αρχικό άρθρο του θέματος, και το widget τοποθετείται μετά από αυτό.
- Η συνθήκη `{% if %}` εξαιρεί τα προσχέδια και τα άρθρα που [απενεργοποιούν τα σχόλια](#pelican-disable-per-article).
- Το `urlId` ταυτοποιεί το νήμα σχολίων του άρθρου. Ορίζεται στο slug του άρθρου. Δείτε [Slugs and Translations](#pelican-slugs-and-translations).
- Το `url` είναι η πλήρης διεύθυνση URL του άρθρου, την οποία το FastComments χρησιμοποιεί για συνδέσμους στα email ειδοποιήσεων και στη σελίδα διαχείρισης. Συμπεριλαμβάνεται μόνο όταν το `SITEURL` είναι πλήρης διεύθυνση.
- Το φίλτρο `tojson` εξάγει κάθε τιμή ως quoted και escaped JavaScript string, οπότε μην προσθέσετε εισαγωγικά γύρω από αυτό.
- Η κλάση `body` δίνει στο widget το πλάτος της στήλης περιεχομένου στο θέμα `notmyidea`.

#### Θέματα με Διαφορετική Δομή

Ο κώδικας απαιτεί το `article.html` του θέματος να ορίζει ένα block με όνομα `content`, όπως κάνουν τα συμπεριλαμβανόμενα θέματα `notmyidea` και `simple`. Αν το widget δεν εμφανίζεται, ανοίξτε το `article.html` του θέματος και χρησιμοποιήστε το όνομα του block που περιέχει το άρθρο.

Αν το θέμα δεν έχει δικό του `article.html`, το Pelican χρησιμοποιεί αυτό από το θέμα `simple`. Σε αυτή την περίπτωση, αλλάξτε την πρώτη γραμμή σε `{% extends "!simple/article.html" %}`.