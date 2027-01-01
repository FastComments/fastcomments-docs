Aby umożliwić redaktorom wybór stron z komentarzami, dodaj pole logiczne do modelu strony i wyświetl je w zakładce `Settings` edytora strony. Ten krok jest opcjonalny.

Dodaj pole i panel do modelu:

[inline-code-attrs-start title = 'blog/models.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
from django.db import models
from wagtail.admin.panels import FieldPanel
from wagtail.models import Page


class BlogPage(Page):
    # Zachowaj istniejące pola i panele.

    comments_enabled = models.BooleanField(
        default=True,
        verbose_name="Show comments",
    )

    settings_panels = Page.settings_panels + [
        FieldPanel("comments_enabled"),
    ]
[inline-code-end]

Utwórz i zastosuj migrację. Zastąp `blog` nazwą swojej aplikacji:

[inline-code-attrs-start title = 'Tworzenie i stosowanie migracji'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
python manage.py makemigrations blog
python manage.py migrate
[inline-code-end]

W szablonie strony sprawdź pole przed dołączeniem szablonu komentarzy:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.comments_enabled %}
    {% include "includes/fastcomments.html" %}
{% endif %}
[inline-code-end]

Przy użyciu `default=True` istniejące strony będą wyświetlać komentarze po migracji. Użyj `default=False`, aby komentarze były wyłączone, dopóki redaktor ich nie włączy.

Aby zmienić to ustawienie, otwórz stronę w panelu administracyjnym Wagtail, wybierz zakładkę `Settings`, zmień `Show comments` i opublikuj stronę. Wyłączenie ustawienia ukrywa widżet, ale nie usuwa komentarzy strony. Pojawią się ponownie po ponownym włączeniu ustawienia.

Dodaj pole, panel i sprawdzenie w szablonie do każdego typu strony, który wymaga tego ustawienia.