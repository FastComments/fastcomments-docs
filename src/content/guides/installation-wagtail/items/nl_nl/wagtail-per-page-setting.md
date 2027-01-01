Om redacteuren te laten kiezen welke pagina's reacties hebben, voeg je een boolean-veld toe aan het paginamodel en toon je het in het `Settings`-tabblad van de pagina-editor. Deze stap is optioneel.

Voeg het veld en het paneel toe aan het model:

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # Behoud je bestaande velden en panelen.

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

Maak de migratie aan en pas deze toe. Vervang `blog` door de naam van je app:

[inline-code-attrs-start title = 'Maak de migratie aan en pas deze toe'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

Controleer in de paginatemplate het veld voordat je de reacties-template opneemt:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

Met `default=True` tonen bestaande pagina's reacties na de migratie. Gebruik `default=False` om reacties uit te schakelen totdat een redacteur ze inschakelt.

Om de instelling te wijzigen, open je de pagina in de Wagtail-admin, selecteer je het `Settings`-tabblad, wijzig je `Show comments` en publiceer je de pagina. Het uitschakelen van de instelling verbergt de widget en verwijdert de reacties van de pagina niet. Ze worden opnieuw getoond zodra de instelling weer wordt ingeschakeld.

Voeg het veld, het paneel en de template-controle toe aan elk paginatype dat de instelling nodig heeft.