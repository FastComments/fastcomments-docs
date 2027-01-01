Για να επιτρέψετε στους συντάκτες να επιλέγουν ποιες σελίδες έχουν σχόλια, προσθέστε ένα boolean πεδίο στο μοντέλο της σελίδας και εμφανίστε το στην καρτέλα `Settings` του επεξεργαστή σελίδας. Αυτό το βήμα είναι προαιρετικό.

Προσθέστε το πεδίο και το panel στο μοντέλο:

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # Keep your existing fields and panels.

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

Δημιουργήστε και εφαρμόστε τη μετάβαση (migration). Αντικαταστήστε το `blog` με το όνομα της εφαρμογής σας:

[inline-code-attrs-start title = 'Δημιουργία και Εφαρμογή της Μετάβασης'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

Στο template της σελίδας, ελέγξτε το πεδίο πριν συμπεριλάβετε το template των σχολίων:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

Με `default=True`, οι υπάρχουσες σελίδες εμφανίζουν σχόλια μετά τη μετάβαση. Χρησιμοποιήστε `default=False` για να παραμένουν τα σχόλια απενεργοποιημένα μέχρι ένας συντάκτης να τα ενεργοποιήσει.

Για να αλλάξετε τη ρύθμιση, ανοίξτε τη σελίδα στο Wagtail admin, επιλέξτε την καρτέλα `Settings`, αλλάξτε το `Show comments` και δημοσιεύστε τη σελίδα. Η απενεργοποίηση της ρύθμισης κρύβει το widget και δεν διαγράφει τα σχόλια της σελίδας. Εμφανίζονται ξανά όταν η ρύθμιση ενεργοποιηθεί ξανά.

Προσθέστε το πεδίο, το panel και τον έλεγχο στο template σε κάθε τύπο σελίδας που χρειάζεται τη ρύθμιση.