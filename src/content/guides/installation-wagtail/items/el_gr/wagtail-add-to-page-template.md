Το Wagtail αποδίδει κάθε τύπο σελίδας με ένα template που ονομάζεται από το μοντέλο της σελίδας. Ένα μοντέλο `BlogPage` σε μια εφαρμογή με όνομα `blog` χρησιμοποιεί το `blog/templates/blog/blog_page.html`, εκτός αν το μοντέλο ορίζει διαφορετικό `template`.

Ανοίξτε το template του τύπου σελίδας που πρέπει να έχει σχόλια, και συμπεριλάβετε το template των σχολίων εκεί όπου πρέπει να εμφανίζονται τα σχόλια:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}
{% load wagtailcore_tags %}

{% block content %}
    <h1>{{ page.title }}</h1>

    {{ page.body|richtext }}

    {% include "includes/fastcomments.html" %}
{% endblock %}
[inline-code-end]

Το υπόλοιπο αυτού του template είναι ένα παράδειγμα. Διατηρήστε τη δική σας σήμανση και προσθέστε μόνο τη γραμμή `{% include %}`. Η γραμμή πρέπει να βρίσκεται μέσα σε ένα `{% block %}`, επειδή το Django δεν εξάγει περιεχόμενο που βρίσκεται εκτός block σε ένα template που επεκτείνει άλλο template.

Επαναλάβετε αυτό το βήμα για κάθε τύπο σελίδας που πρέπει να έχει σχόλια. Συμπεριλάβετε το template μία φορά ανά σελίδα.

Το συμπεριλαμβανόμενο template διαβάζει τις μεταβλητές `page` και `request` από το template της σελίδας. Το Wagtail παρέχει το `page` σε κάθε template σελίδας. Η μεταβλητή `request` απαιτεί τον context processor `django.template.context_processors.request`, ο οποίος είναι ενεργοποιημένος σε έργα που δημιουργούνται με το `wagtail start`.

Αναπτύξτε τις αλλαγές του template και ανοίξτε μια δημοσιευμένη σελίδα. Το widget σχολίων εμφανίζεται εκεί όπου συμπεριλήφθηκε το template.