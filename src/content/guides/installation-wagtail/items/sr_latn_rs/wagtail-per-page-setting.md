Da biste omogućili urednicima da biraju na kojim stranicama postoje komentari, dodajte logičko polje u model stranice i prikažite ga u `Settings` tabu uređivača stranica. Ovaj korak je opciono.

Dodajte polje i panel u model:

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

Kreirajte i primenite migraciju. Zamenite `blog` imenom vaše aplikacije:

[inline-code-attrs-start title = 'Kreiranje i primena migracije'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

U šablonu stranice, proverite polje pre uključivanja šablona za komentare:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

Sa `default=True`, postojeće stranice prikazuju komentare nakon migracije. Koristite `default=False` da komentari budu isključeni dok ih urednik ne uključi.

Da biste promenili podešavanje, otvorite stranicu u Wagtail admin panelu, izaberite `Settings` tab, promenite `Show comments` i objavite stranicu. Isključivanje podešavanja sakriva vidžet i ne briše komentare stranice. Ponovo se prikazuju kada se podešavanje ponovo uključi.

Dodajte polje, panel i proveru u šablonu za svaki tip stranice kojem je potrebno ovo podešavanje.