Da bi urednicima omogućili odabir stranica na kojima će biti komentari, dodajte logičko polje u model stranice i prikažite ga u `Settings` tabu uređivača stranica. Ovaj korak nije obavezan.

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

Kreirajte i primijenite migraciju. Zamijenite `blog` nazivom svoje aplikacije:

[inline-code-attrs-start title = 'Kreirajte i Primijenite Migraciju'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

U predlošku stranice provjerite polje prije uključivanja predloška komentara:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

S `default=True`, postojeće stranice prikazuju komentare nakon migracije. Koristite `default=False` da komentari budu isključeni dok ih urednik ne uključi.

Za promjenu postavke otvorite stranicu u Wagtail admin sučelju, odaberite `Settings` tab, promijenite `Show comments` i objavite stranicu. Isključivanje postavke skriva widget i ne briše komentare stranice. Ponovno se prikazuju kada se postavka ponovno uključi.

Dodajte polje, panel i provjeru u predlošku za svaku vrstu stranice kojoj treba ova postavka.