For at lade redaktører vælge, hvilke sider der har kommentarer, skal du tilføje et boolesk felt til sidemodellen og vise det i sideeditorens `Settings`-fane. Dette trin er valgfrit.

Tilføj feltet og panelet til modellen:

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # Behold dine eksisterende felter og panels.

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

Opret og anvend migrationen. Erstat `blog` med navnet på din app:

[inline-code-attrs-start title = 'Opret og Anvend Migrationen'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

I sidetemplate'en skal du tjekke feltet, før du inkluderer kommentar-template'en:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

Med `default=True` viser eksisterende sider kommentarer efter migrationen. Brug `default=False` for at have kommentarer slået fra, indtil en redaktør slår dem til.

For at ændre indstillingen skal du åbne siden i Wagtail-admin, vælge `Settings`-fanen, ændre `Show comments` og udgive siden. At slå indstillingen fra skjuler widget'en og sletter ikke sidens kommentarer. De vises igen, når indstillingen slås til igen.

Tilføj feltet, panelet og template-tjekket til hver sidetype, der har brug for indstillingen.