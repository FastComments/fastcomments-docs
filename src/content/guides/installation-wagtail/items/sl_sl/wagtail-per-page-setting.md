Če želite urednikom omogočiti izbiro strani s komentarji, dodajte logično polje modelu strani in ga prikažite v zavihku `Settings` urejevalnika strani. Ta korak je neobvezen.

Dodajte polje in panel modelu:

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

Ustvarite in uporabite migracijo. Zamenjajte `blog` z imenom vaše aplikacije:

[inline-code-attrs-start title = 'Ustvarjanje in uporaba migracije'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

V predlogi strani preverite polje pred vključitvijo predloge za komentarje:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

Z `default=True` obstoječe strani po migraciji prikazujejo komentarje. Uporabite `default=False`, da so komentarji izklopljeni, dokler jih urednik ne vklopi.

Za spremembo nastavitve odprite stran v Wagtail administraciji, izberite zavihek `Settings`, spremenite `Show comments` in objavite stran. Izključitev nastavitve skrije widget in ne izbriše komentarjev strani. Ponovno se prikažejo, ko je nastavitev ponovno vklopljena.

Dodajte polje, panel in preverjanje v predlogi vsaki vrsti strani, ki potrebuje to nastavitev.