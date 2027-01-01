Τα θέματα `mkdocs` και `readthedocs` δεν διαθέτουν πρότυπο για σχόλια. Το widget προστίθεται επεκτείνοντας το block `content` στο `main.html`.

Στον ριζικό φάκελο του project σας (τον φάκελο που περιέχει το `mkdocs.yml`), δημιουργήστε έναν φάκελο με όνομα `overrides`. Ορίστε τον ως `custom_dir` του θέματος στο `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

Για το θέμα Read the Docs, χρησιμοποιήστε `name: readthedocs`. Ορίστε το `site_url` στη διεύθυνση όπου δημοσιεύεται ο ιστότοπος, ώστε το FastComments να λαμβάνει το πλήρες URL κάθε σελίδας.

Δημιουργήστε το `overrides/main.html` με το εξής περιεχόμενο:

[inline-code-attrs-start title = 'overrides/main.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}

{% block content %}
{{ super() }}
{% if page and page.meta.comments %}
<div class="col-md-9 offset-md-3">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: {{ (page.meta.comments_id or "/" ~ page.url) | tojson }},
            {% if page.canonical_url %}
            url: {{ page.canonical_url | tojson }},
            {% endif %}
            pageTitle: {{ page.title | striptags | tojson }}
        });
    </script>
</div>
{% endif %}
{% endblock %}
[inline-code-end]

Αντικαταστήστε το `demo` με το tenant ID σας, το οποίο εμφανίζεται στο [code snippet στον λογαριασμό σας στο FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Το `{{ super() }}` εξάγει το αρχικό περιεχόμενο σελίδας του θέματος, και το widget τοποθετείται μετά από αυτό. Οι κλάσεις `col-md-9 offset-md-3` ευθυγραμμίζουν το widget με τη στήλη περιεχομένου του θέματος `mkdocs`. Δεν έχουν καμία επίδραση στο θέμα `readthedocs`.

Αν το `overrides/main.html` υπάρχει ήδη, προσθέστε το block `content` στο υπάρχον αρχείο.

#### Επιλογή των Σελίδων

Το widget εμφανίζεται σε σελίδες που ορίζουν `comments: true` στο front matter τους:

[inline-code-attrs-start title = 'Page Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

Για να εμφανίζονται σχόλια σε κάθε σελίδα εκτός από εκείνες που ορίζουν `comments: false`, αλλάξτε τη συνθήκη στο `main.html`:

[inline-code-attrs-start title = 'Συνθήκη για Όλες τις Σελίδες'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Σκοτεινή Λειτουργία

Το widget ανιχνεύει ένα σκοτεινό φόντο σελίδας κατά τη φόρτωση της σελίδας. Αν το `user_color_mode_toggle` είναι ενεργοποιημένο στο θέμα `mkdocs` και ένας επισκέπτης αλλάξει τη λειτουργία χρωμάτων, το widget αλλάζει στην επόμενη φόρτωση σελίδας. Για να το αλλάξετε αμέσως, καλέστε τη συνάρτηση `update` του widget όπως περιγράφεται στο [Toggling Dark Mode](/guide-customizations-and-configuration.html#has-dark-background-toggle).